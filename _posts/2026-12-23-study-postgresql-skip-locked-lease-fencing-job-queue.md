---
layout: post
title: "PostgreSQL 작업 큐 실전: SKIP LOCKED, Lease, Fencing Token으로 중복 실행과 작업 유실 다루기"
date: 2026-12-23 11:40:00 +0900
categories: [sql]
tags: [study, sql, postgresql, job-queue, skip-locked, lease, fencing-token, concurrency, retry, operations]
permalink: /sql/2026/12/23/study-postgresql-skip-locked-lease-fencing-job-queue.html
---

## 문제: 행을 가져오는 것과 작업을 끝내는 것은 다른 사건이다

주문이 확정되면 영수증을 발송하는 워커를 만든다고 하자. 처음에는 `SELECT ... WHERE status = 'pending' LIMIT 1`로 작업을 찾고, 처리한 뒤 `UPDATE`로 완료 표시를 한다. 워커가 하나일 때는 잘 동작한다. 인스턴스를 둘로 늘리는 순간 둘 다 같은 행을 읽을 수 있다. 반대로 조회 시점에 곧바로 `running`으로 바꾸면 중복 선택은 줄지만, 워커가 외부 API 호출 중 죽었을 때 그 행은 영원히 `running`에 남는다.

여기서 해결해야 할 문제는 최소 네 가지다.

1. 동시에 살아 있는 워커들이 같은 작업을 *청구(claim)*하지 않게 한다.
2. 청구 직후 프로세스가 죽어도 작업이 다시 나타나게 한다.
3. 오래된 워커가 뒤늦게 돌아와 새 워커의 결과를 덮어쓰지 않게 한다.
4. 외부 API까지 포함해 중복 효과를 어떻게 제한할지 정한다.

`FOR UPDATE SKIP LOCKED`는 첫 번째 문제를 풀기 위한 도구다. 나머지 세 문제를 자동으로 해결하지는 않는다. 특히 데이터베이스 트랜잭션과 외부 API 호출 사이에는 원자적 커밋이 없다. 이 경계를 이해하지 않고 "정확히 한 번 실행"을 약속하면 장애 상황에서 잘못된 보장을 하게 된다.

이 글은 PostgreSQL을 작은 작업 큐로 사용할 때의 설계와 실패 실험을 다룬다. 대량 스트리밍이나 장기 보관용 로그의 대체재라고 주장하지 않는다. 기존의 일반적인 잠금·격리 수준 글에서 한 단계 더 나아가 **청구, 재청구, 완료의 상태 전이 전체**를 설계한다.

## 1. 먼저 보장 수준을 분리한다

작업 처리에는 세 종류의 "한 번"이 있다.

- **한 워커만 현재 소유:** 같은 시점에 유효한 청구를 하나로 제한한다. 행 잠금과 원자적 `UPDATE`가 담당한다.
- **실패 후 결국 다시 시도:** 워커가 죽으면 임대(lease) 만료 후 다른 워커가 가져간다. 그 대가로 이전 워커가 실제로 살아 있었다면 일시적으로 실행이 겹칠 수 있다.
- **외부 효과가 한 번만 발생:** 결제·발송 시스템의 멱등 키, 수신자 측 고유 제약, 또는 별도 조정 프로토콜이 필요하다. PostgreSQL 행 잠금만으로는 보장할 수 없다.

예를 들어 워커가 이메일 API 요청을 성공시킨 직후, 완료 `UPDATE` 전에 죽었다면 DB에는 아직 미완료로 보인다. 재시도하면 이메일을 다시 보낼 수 있다. 반대로 API 호출 전에 완료로 표시하면, 완료 커밋 직후 죽을 때 이메일을 영원히 보내지 않는다. 둘 다 DB 한 곳의 트랜잭션만으로 피할 수 없는 간극이다.

따라서 이 설계의 기본 약속은 **적어도 한 번 시도(at-least-once attempt)**와 **현재 청구의 원자성**이다. 외부 효과의 중복 방지는 별도의 멱등성 계약으로 제공한다. "정확히 한 번"이라는 문구보다 어떤 경계에서 중복이 허용되는지 문서화하는 편이 운영에 안전하다.

## 2. 상태와 소유권을 데이터로 표현한다

다음 스키마는 예시이며, 서비스별 보존 기간과 payload 크기는 별도로 정해야 한다. `claim_version`은 작업을 새로 청구할 때마다 증가하는 fencing token이다. `lease_until`은 워커의 로컬 시계가 아니라 DB 시계로 계산한다.

```sql
CREATE TABLE job_queue (
    id             bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    job_key        text NOT NULL UNIQUE,
    kind           text NOT NULL,
    payload        jsonb NOT NULL,
    status         text NOT NULL DEFAULT 'pending',
    priority       integer NOT NULL DEFAULT 0,
    available_at   timestamptz NOT NULL DEFAULT now(),
    attempts       integer NOT NULL DEFAULT 0,
    max_attempts   integer NOT NULL DEFAULT 5,
    claim_version  bigint NOT NULL DEFAULT 0,
    worker_id      text,
    lease_until    timestamptz,
    created_at     timestamptz NOT NULL DEFAULT now(),
    finished_at    timestamptz,
    last_error     text,
    CONSTRAINT job_status_check
      CHECK (status IN ('pending', 'running', 'succeeded', 'dead')),
    CONSTRAINT job_attempts_check
      CHECK (attempts >= 0 AND max_attempts > 0),
    CONSTRAINT job_running_owner_check
      CHECK (
        (status = 'running' AND worker_id IS NOT NULL AND lease_until IS NOT NULL)
        OR
        (status <> 'running' AND worker_id IS NULL AND lease_until IS NULL)
      )
);

CREATE INDEX job_queue_pending_pick_idx
  ON job_queue (priority DESC, available_at, id)
  WHERE status = 'pending';

CREATE INDEX job_queue_expired_lease_idx
  ON job_queue (lease_until, id)
  WHERE status = 'running';
```

`job_key`는 생산자가 같은 논리 작업을 두 번 넣지 않기 위한 키다. 예를 들어 `receipt:order-1842`처럼 도메인 사건에 묶는다. 같은 키로 서로 다른 payload를 보내는 버그를 감추지 않도록, `ON CONFLICT DO NOTHING`을 무조건 성공으로 취급하기보다 기존 행의 payload 또는 해시를 비교하는 정책이 좋다. 고유 키는 큐에 **중복 행이 생성되는 것**을 막지만, 처리 도중 외부 효과의 중복 실행은 막지 않는다.

`pending`은 청구 가능, `running`은 임대 중, `succeeded`는 성공, `dead`는 정책상 자동 재시도를 멈춘 상태다. `attempts`는 **실제 청구 횟수**로 정의한다. 네트워크 호출 수나 외부 시스템의 성공 횟수와 같지 않을 수 있다. 지표 이름도 그에 맞춰 붙여야 혼동이 없다.

`payload`는 필요한 최소 정보만 둔다. 큰 문서나 비밀을 큐 행에 그대로 넣으면 인덱스, WAL, 백업, 접근 통제가 모두 어려워진다. 큰 본문은 안전한 저장소에 두고 참조와 버전을 넣는 편이 낫다. 워커가 서로 다른 소프트웨어 버전을 실행할 수 있으므로 payload 스키마 버전도 명시하는 것이 좋다.

## 3. 청구는 한 SQL 문장, 외부 작업은 트랜잭션 밖에서

아래 문장은 준비된 `pending` 행을 잠그고, 선택한 행만 `running`으로 바꾼 뒤 소유권 정보를 반환한다. `:worker_id`와 `:batch_size`는 애플리케이션 바인딩 파라미터를 뜻하는 의사 표기다.

```sql
WITH picked AS MATERIALIZED (
    SELECT id
    FROM job_queue
    WHERE status = 'pending'
      AND available_at <= statement_timestamp()
    ORDER BY priority DESC, available_at, id
    LIMIT :batch_size
    FOR UPDATE SKIP LOCKED
)
UPDATE job_queue AS j
SET status        = 'running',
    worker_id     = :worker_id,
    attempts      = j.attempts + 1,
    claim_version = j.claim_version + 1,
    lease_until   = statement_timestamp() + interval '2 minutes',
    last_error    = NULL
FROM picked
WHERE j.id = picked.id
RETURNING j.id, j.kind, j.payload, j.attempts,
          j.claim_version, j.lease_until;
```

이 문장을 짧은 트랜잭션에서 실행하고 **커밋한 뒤** 반환된 작업을 처리한다. 오토커밋으로 이 한 문장을 실행해도 된다. 선택과 상태 변경을 별도 트랜잭션으로 나누면 잠금이 사라지는 틈이 생긴다. 반대로 API 호출이 끝날 때까지 트랜잭션을 열어 두면 행 잠금·커넥션·오래된 스냅샷을 오래 붙잡고, 장애 시 롤백으로 청구 기록도 사라진다.

`SKIP LOCKED`는 다른 트랜잭션이 잠근 행을 기다리지 않고 건너뛴다. 공식 문서는 이로 인해 일관되지 않은 뷰가 생길 수 있으며 일반적인 조회에는 적합하지 않고 큐처럼 여러 소비자가 테이블을 나눠 가져가는 경우에 유용하다고 설명한다. **빈 결과는 큐가 비었다는 증거가 아니다.** 지금 잠겨 있는 행이나 아직 `available_at`이 오지 않은 행이 있을 수 있다. 빈 응답에는 짧은 백오프와 알림 메커니즘을 결합하되, 알림을 놓쳐도 폴링으로 회복되게 한다.

`SKIP LOCKED`는 행 잠금에 적용된다. 필요한 테이블 수준 잠금까지 비차단으로 만드는 스위치가 아니다. DDL 또는 테이블 수준 잠금이 경합하면 이 쿼리도 기다릴 수 있다. 운영 환경에서는 `lock_timeout`과 전체 요청 제한 시간을 구분해 설정한다.

정렬은 절대적인 선입선출 보장이 아니다. 잠긴 최상위 작업은 건너뛰고 뒤 작업이 선택된다. `READ COMMITTED`에서 `ORDER BY`와 잠금이 함께 있을 때 동시 변경으로 반환 순서가 기대와 다를 수 있다는 점도 공식 문서가 경고한다. 우선순위와 공정성이 엄격한 요구라면 이 패턴 하나로 해결하지 말고 별도의 스케줄러/파티션 정책을 둔다. 높은 우선순위가 계속 유입되면 낮은 우선순위는 굶을 수 있다.

## 4. 완료에는 "내가 아직 소유자인가" 검사를 포함한다

워커는 청구 결과의 `id`, `worker_id`, `claim_version`을 함께 보관한다. 성공 처리는 다음과 같이 조건부로 한다.

```sql
UPDATE job_queue
SET status = 'succeeded',
    worker_id = NULL,
    lease_until = NULL,
    finished_at = statement_timestamp()
WHERE id = :id
  AND status = 'running'
  AND worker_id = :worker_id
  AND claim_version = :claim_version
  AND lease_until > statement_timestamp()
RETURNING id;
```

반환 행이 1개면 이 청구의 완료가 반영됐다. 0개면 **성공으로 간주하지 않는다**. 임대가 끝났거나, 다른 워커가 재청구했거나, 운영자가 상태를 바꿨을 수 있다. 원인을 조회해 기록하되 오래된 워커가 새 상태를 덮지 않도록 한다. `worker_id`는 인스턴스마다 유일하게 생성하고 재시작 후 재사용하지 않는 편이 진단에 좋지만, 핵심 안전장치는 단조 증가하는 `claim_version`이다.

임대가 실제 처리 도중 끝날 수 있다면 heartbeat로 연장한다.

```sql
UPDATE job_queue
SET lease_until = statement_timestamp() + interval '2 minutes'
WHERE id = :id
  AND status = 'running'
  AND worker_id = :worker_id
  AND claim_version = :claim_version
  AND lease_until > statement_timestamp()
RETURNING lease_until;
```

0행이 반환되면 소유권을 잃었다. 가능한 외부 작업을 중단하고 결과를 성공으로 기록하지 않는다. 그러나 이미 외부 시스템에서 수행 중인 요청은 취소가 불가능할 수 있다. 그래서 **DB 내부 fencing과 외부 효과의 멱등성은 다른 층**이다. 외부 API가 멱등 키를 지원하면 `job_key`를 요청에 전달한다. 외부 저장소를 직접 쓴다면 거기에도 작업 키나 token을 검사하는 고유 제약/조건부 쓰기를 설계한다. 외부 API가 아무 보장도 제공하지 않으면 "중복될 수 있음"을 업무 요구사항으로 명시해야 한다.

임대 길이는 평균 처리 시간이 아니라 지연 분포의 긴 꼬리, 네트워크 타임아웃, 프로세스 일시 정지까지 고려한다. 너무 짧으면 불필요한 중복 시도가 늘고, 너무 길면 장애 복구가 느려진다. heartbeat 간격은 임대보다 충분히 짧아야 하지만 DB를 과도하게 두드리지 않도록 관측값으로 조정한다. DB가 잠시 느려져 heartbeat가 실패하는 상황도 정상 장애 시나리오에 넣는다.

## 5. 만료 복구는 무조건 pending으로 되돌리는 작업이 아니다

재청구는 만료된 `running` 행을 먼저 `pending`으로 옮겨도 되고, 바로 새 워커에게 넘겨도 된다. 여기서는 운영자가 원인을 볼 수 있게 별도 복구 배치를 둔다. 한 번에 전체 테이블을 갱신하지 않고 작은 묶음으로 처리한다.

```sql
WITH expired AS MATERIALIZED (
    SELECT id
    FROM job_queue
    WHERE status = 'running'
      AND lease_until <= statement_timestamp()
    ORDER BY lease_until, id
    LIMIT 100
    FOR UPDATE SKIP LOCKED
)
UPDATE job_queue AS j
SET status = CASE
               WHEN j.attempts >= j.max_attempts THEN 'dead'
               ELSE 'pending'
             END,
    worker_id = NULL,
    lease_until = NULL,
    available_at = CASE
                     WHEN j.attempts >= j.max_attempts
                       THEN j.available_at
                     ELSE statement_timestamp() + interval '30 seconds'
                   END,
    last_error = 'lease expired before acknowledgement'
FROM expired
WHERE j.id = expired.id
RETURNING j.id, j.status, j.attempts;
```

복구와 heartbeat가 같은 행에 동시에 접근해도 행 잠금이 직렬화한다. heartbeat가 먼저 유효하게 연장했다면 복구 쿼리는 그 새 버전을 조건에 맞춰 재평가해야 하고, 더는 만료되지 않은 행은 대상에서 제외된다. 이 경쟁을 운영 DB 버전에서 실제로 시험하는 것이 중요하다. 또한 `max_attempts`는 실패 작업이 영원히 순환하지 않도록 하는 정책이지 복구 수단을 없애는 이유가 아니다. `dead` 행에는 운영자 재구동 절차, 원인 수정, 감사 기록을 마련한다.

실패를 워커가 명시적으로 알아낸 경우도 같은 소유권 조건을 사용한다. 재시도 가능한 오류는 `pending`과 다음 `available_at`으로, 영구 오류 또는 횟수 소진은 `dead`로 보낸다. 무작정 같은 간격으로 재시도하면 외부 시스템 장애 때 모든 워커가 동시에 몰린다. 지수 백오프와 상한, 작은 jitter를 애플리케이션에서 계산해 바인딩한다. 오류 문자열에는 개인정보나 인증 정보를 넣지 않는다.

```sql
UPDATE job_queue
SET status = CASE WHEN attempts >= max_attempts THEN 'dead'
                  ELSE 'pending' END,
    worker_id = NULL,
    lease_until = NULL,
    available_at = :next_available_at,
    last_error = :sanitized_error
WHERE id = :id
  AND status = 'running'
  AND worker_id = :worker_id
  AND claim_version = :claim_version
  AND lease_until > statement_timestamp()
RETURNING id, status;
```

여기서도 0행은 소유권 상실이다. 다른 워커가 이미 재청구한 작업을 이전 워커의 실패로 되돌려서는 안 된다.

## 6. 두 세션으로 실패 모드를 재현한다

실험은 테스트 DB에서 별도 연결 A/B를 열고 실행한다. 첫 실험은 원자적 청구를 확인한다.

1. 준비된 `pending` 행 하나를 삽입한다.
2. A에서 `BEGIN` 후 청구 SQL을 실행하되 커밋하지 않는다.
3. B에서 같은 청구 SQL을 실행한다. B는 A가 잠근 행을 건너뛰며 0행을 받을 수 있다.
4. A를 `ROLLBACK`한다. B가 다시 청구하면 그 행을 가져올 수 있다.

두 번째 실험은 커밋 이후 워커 사망이다. A가 청구를 커밋하고 종료해도 작업은 `running`으로 남는다. 테스트용으로 임대를 짧게 주고 만료 후 복구 배치를 실행한다. 새 워커 B가 재청구하면 `claim_version`이 증가해야 한다. A가 옛 token으로 완료 `UPDATE`를 시도하면 반드시 0행이어야 한다. A가 token 검사를 빼면 B의 새 작업을 완료 처리할 수 있다는 것이 이 설계에서 가장 중요한 회귀 테스트다.

세 번째 실험은 외부 효과의 모호성이다. A가 모의 수신자에 효과를 반영하고, 완료 커밋 전에 종료되도록 장애를 주입한다. B의 재시도에서는 같은 `job_key`를 사용한다. 수신자가 이 키로 중복을 거절하거나 이전 결과를 반환하는지 확인한다. 그렇지 않다면 DB 상태가 아무리 정확해도 효과가 두 번 발생한다. 이 테스트를 빼고 "중복 처리 방지 완료"라고 보고해서는 안 된다.

부하 테스트에서는 단지 초당 청구 수만 보지 않는다. 워커 수가 늘 때 중복 외부 효과 수, 청구 0행 비율, 임대 만료 수, 낮은 우선순위 작업의 대기 시간, 재시도 누적량을 함께 본다. `EXPLAIN (ANALYZE, BUFFERS)`는 실제 쿼리를 실행하므로 운영에서 무심코 쓰지 말고 테스트 환경이나 안전한 트랜잭션 경계에서 사용한다. 데이터 분포가 바뀌면 부분 인덱스가 여전히 유리한지도 다시 확인한다.

## 7. 운영 한계와 선택 기준

PostgreSQL 큐의 장점은 기존 트랜잭션과 같은 DB에서 작업 행을 생성할 수 있다는 점이다. 예컨대 주문 변경과 작업 생성은 하나의 DB 트랜잭션으로 묶을 수 있다. 다만 발송 자체까지 묶이는 것은 아니다. `NOTIFY`를 추가하면 폴링 지연을 줄일 수 있지만, 알림은 내구성 있는 작업 기록이 아니므로 큐 테이블이 진실의 원천이어야 한다.

쓰기·재시도가 많은 큐 테이블은 행 갱신과 삭제로 유지관리 비용이 든다. `pending`과 `running` 인덱스의 크기, autovacuum 진행, 오래된 트랜잭션, WAL 증가, DB 커넥션 수를 함께 관찰한다. 청구 batch를 무작정 크게 잡으면 트랜잭션 하나가 더 많은 행을 잠그고 워커 한 대에 작업이 몰린다. 각 워커가 처리할 수 있는 동시성보다 훨씬 많이 선점하지 않는 편이 안전하다.

반면 독립적인 소비자 그룹, 장기 리플레이, 높은 처리량, 세밀한 보존·분배 요구가 주된 문제라면 전용 메시징 시스템이 더 적합할 수 있다. 그렇더라도 외부 효과의 멱등성, 재시도, dead-letter, 관측은 사라지지 않는다. 기술을 바꾸기 전에 어떤 보장이 필요한지 먼저 쓰는 것이 핵심이다.

배포 전 체크리스트:

- 청구 SQL과 커밋의 경계가 외부 호출보다 앞에 있는가?
- 모든 완료·실패·heartbeat 문장에 현재 `claim_version` 조건이 있는가?
- 임대 만료 후 복구 및 `dead` 전환을 실제로 시험했는가?
- 외부 수신자의 멱등 키 계약 또는 중복 허용 정책이 있는가?
- 오래 걸리는 작업과 짧은 작업의 임대·batch 정책을 구분했는가?
- `SKIP LOCKED`의 빈 결과를 "작업 없음"으로 단정하지 않는가?
- 큐 적체, 가장 오래 기다린 작업, 만료, 재시도, 최종 실패를 알림으로 볼 수 있는가?

## 근거 문서

- [PostgreSQL: SELECT — Locking Clause, SKIP LOCKED, ORDER BY 주의사항](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
- [PostgreSQL: UPDATE — FROM과 RETURNING](https://www.postgresql.org/docs/current/sql-update.html)
- [PostgreSQL: Explicit Locking — 행 잠금과 교착 상태](https://www.postgresql.org/docs/current/explicit-locking.html)
- [PostgreSQL: Transaction Isolation — READ COMMITTED와 동시 UPDATE](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED)
- [PostgreSQL: WITH Queries — 데이터 변경 문장과 RETURNING](https://www.postgresql.org/docs/current/queries-with.html#QUERIES-WITH-MODIFYING)
