---
layout: post
title: "Kubernetes StatefulSet 스토리지 운영: PVC 보존, 토폴로지, 장애 복구의 실제 경계"
date: 2026-12-30 11:40:00 +0900
categories: [data-infra]
tags: [study, data-infra, kubernetes, statefulset, pvc, persistent-volume, storageclass, csi, disaster-recovery]
permalink: /data-infra/2026/12/30/study-kubernetes-statefulset-pvc-retention-topology-recovery.html
---

## 문제: Pod는 다시 떴는데 서비스는 복구되지 않았다

상태를 가진 서비스를 StatefulSet으로 배포했다. 노드가 죽자 `store-0`이 다른 노드에서 재생성되었지만 `Pending`에 머물렀다. 운영자는 “StatefulSet이면 디스크도 자동으로 따라온다”고 생각해 Pod를 강제 삭제했다. 그러나 기존 노드의 프로세스가 정말 종료됐는지 확인하지 못했고, 새 Pod에는 볼륨이 붙지 않았다.

여기에는 서로 다른 네 가지 문제가 섞여 있다.

1. **Pod 정체성:** 같은 ordinal인 `store-0`을 다시 만든다.
2. **볼륨 소유권:** 같은 PVC를 다시 참조한다.
3. **스토리지 접근성:** 새 노드에서 해당 PV를 실제로 붙이고 마운트할 수 있는가?
4. **데이터 일관성:** 이전 프로세스가 멈췄고, 디스크 내용이 복구 가능한가?

StatefulSet은 앞의 두 가지를 관리하는 데 도움을 주지만, 뒤의 두 가지를 자동 보장하지 않는다. 특히 PVC 보존은 **백업**이 아니고, `ReadWriteOnce`는 **애플리케이션 수준의 단일 작성자 합의**가 아니다. 이 글은 스토리지 장애 복구를 설계할 때 각 경계를 분리하는 실무 절차를 다룬다. Kubernetes/CSI 드라이버와 스토리지 공급자의 실제 동작은 클러스터에서 검증해야 한다.

## 1. 리소스 관계부터 정확히 그린다

```text
StatefulSet store (replicas: 2)
  ├─ Pod store-0 ── PVC data-store-0 ── PV pv-a ── 실제 디스크 A
  └─ Pod store-1 ── PVC data-store-1 ── PV pv-b ── 실제 디스크 B
```

`volumeClaimTemplates`의 항목 하나당 **각 Pod에 별도 PVC 하나**가 생긴다. Pod가 다시 스케줄되면 같은 ordinal에 연결된 기존 PVC를 사용한다. 그러나 PVC 객체가 남아 있다는 사실만으로 데이터가 안전하거나 다른 가용 영역에서 마운트 가능하다는 뜻은 아니다.

| 질문 | Kubernetes에서 확인할 대상 | 보장하지 않는 것 |
| --- | --- | --- |
| 같은 이름의 Pod인가? | StatefulSet ordinal, Pod UID | 이전 프로세스 종료, 동일한 파일 내용 |
| 같은 볼륨을 요청하는가? | PVC 이름과 `spec.volumeName` | 백엔드 디스크의 건강 상태 |
| 어디에 붙일 수 있는가? | PV `nodeAffinity`, StorageClass, CSI 드라이버 | 다른 zone으로의 자동 복제 |
| 언제 삭제되는가? | StatefulSet PVC retention, PV reclaim policy | 복구 가능한 백업 존재 |

특히 **PVC 삭제 정책과 PV reclaim policy는 다른 단계**다. StatefulSet이 PVC를 남겨도 PV는 그대로 바인딩된다. 반대로 PVC를 삭제하면 PV의 reclaim policy에 따라 백엔드 볼륨이 삭제되거나 관리자가 회수해야 할 수 있다. 동적 프로비저닝 PV의 reclaim policy는 StorageClass에서 상속될 수 있고, StorageClass의 기본 reclaim policy는 `Delete`다. 따라서 “StatefulSet 삭제 시 PVC를 남긴다”와 “PVC 삭제 후 실제 디스크도 남긴다”를 각각 확인해야 한다.

## 2. 예시 배포: 보존 정책을 숨기지 않는다

아래는 볼륨 수명 주기를 실험하기 위한 **테스트용** 단일 replica 예시다. 실제 데이터베이스의 복제·복구 설계를 대신하지 않는다. `storageClassName`은 클러스터에서 실제로 존재하는 클래스로 바꾸어야 한다. 사용한 이미지와 경로는 Kubernetes 공식 StatefulSet 예제의 nginx 계열을 따른다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: store
spec:
  clusterIP: None
  selector:
    app: store
  ports:
    - name: http
      port: 80
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: store
spec:
  serviceName: store
  replicas: 1
  selector:
    matchLabels:
      app: store
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
    whenScaled: Retain
  template:
    metadata:
      labels:
        app: store
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: web
          image: registry.k8s.io/nginx-slim:0.24
          ports:
            - name: http
              containerPort: 80
          volumeMounts:
            - name: data
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: example-csi
        resources:
          requests:
            storage: 1Gi
```

Headless Service는 Pod별 안정적인 네트워크 이름을 위한 것이다. `serviceName`과 Service 이름을 맞춘다. `persistentVolumeClaimRetentionPolicy`의 `whenDeleted`와 `whenScaled`는 각각 StatefulSet 삭제와 축소 때 해당 PVC를 유지할지 결정한다. 기본값은 `Retain`이지만 예시처럼 의도를 명시하면 운영자가 삭제 범위를 읽기 쉽다. 운영 클러스터의 Kubernetes 버전과 feature gate에서 이 필드를 지원하는지도 적용 전에 확인한다.

`ReadWriteOnce`는 한 **노드**에서 read-write 마운트를 허용하는 접근 모드다. 한 노드에 있는 두 Pod가 같은 볼륨에 접근할 수 있으므로, 이것만으로 “오직 한 Pod만 쓴다”는 계약을 만들 수 없다. Kubernetes 문서는 지원되는 환경에서 `ReadWriteOncePod` 사용을 권장한다. 다만 CSI 드라이버와 관련 구성 요소의 지원을 먼저 확인해야 하며, 그 경우에도 원격의 살아 있는 프로세스나 애플리케이션의 split-brain 문제를 스토리지 접근 모드 하나로 해결했다고 간주하지 않는다.

## 3. 생성 시점의 함정: PVC는 Bound인데 Pod는 Pending

StorageClass의 `volumeBindingMode`는 볼륨을 언제 바인딩하고 프로비저닝할지 정한다.

- `Immediate`: PVC를 만들 때 곧바로 바인딩한다. 토폴로지 제약이 있는 디스크라면 Pod가 필요한 노드/zone을 알기 전에 볼륨 위치가 정해져 Pod를 스케줄할 수 없을 수 있다.
- `WaitForFirstConsumer`: 그 PVC를 사용하는 Pod가 생길 때까지 바인딩/프로비저닝을 미룬다. 스케줄러가 Pod의 제약과 스토리지 토폴로지를 함께 고려할 수 있다. CSI 드라이버의 지원 여부를 확인한다.

```bash
kubectl get storageclass example-csi -o yaml
kubectl get pod store-0 -o wide
kubectl describe pod store-0
kubectl get pvc data-store-0 -o wide
kubectl describe pvc data-store-0
kubectl get pv "$(kubectl get pvc data-store-0 -o jsonpath='{.spec.volumeName}')" -o yaml
```

`Pending`이면 무작정 Pod를 지우지 말고 **Pod Events → PVC Events → PV의 `nodeAffinity` → CSI 컨트롤러/노드 로그** 순으로 본다. 원인이 용량 부족인지, 허용 zone 부재인지, attach 실패인지에 따라 처방이 달라진다. `WaitForFirstConsumer`를 사용하면서 Pod의 `nodeName`을 직접 지정하면 스케줄러를 우회해 PVC가 Pending에 남을 수 있다는 공식 문서의 주의사항도 확인한다. 필요한 경우 `nodeSelector` 등 스케줄러가 이해하는 제약을 사용한다.

여기서 중요한 설계 선택은 **생성 시 배치**와 **장애 시 이동성**이 다르다는 점이다. `WaitForFirstConsumer`는 최초 배치를 도와줄 뿐, 이미 특정 zone에 만들어진 볼륨을 장애 시 다른 zone으로 복제하지 않는다. 지역 제한 디스크라면 대체 Pod 역시 그 디스크에 접근 가능한 위치가 필요하다.

## 4. 장애 대응: 어떤 조치를 먼저 해도 되는가?

다음 순서를 “Pod가 안 뜬다”는 한 줄짜리 장애에 공통으로 적용하지 않는다.

### A. Pod만 종료되고 볼륨은 정상

StatefulSet 컨트롤러가 같은 ordinal의 Pod를 다시 만든다. PVC 이름·PV 바인딩·마운트 결과를 확인하고, 애플리케이션의 시작 로그에서 저널 재생이나 무결성 검사 결과를 확인한다. **Ready**는 서비스가 트래픽을 받을 수 있다는 신호일 뿐, 저장된 데이터가 모두 일관적이라는 증명은 아니다. 데이터 검증 쿼리나 체크섬 등 애플리케이션별 확인이 필요하다.

### B. 노드가 응답하지 않아 이전 Pod의 종료를 확인할 수 없음

이때 `kubectl delete pod --force --grace-period=0`을 “빠른 복구 명령”으로 외우면 위험하다. Kubernetes의 강제 삭제 문서는 kubelet이 Pod 종료를 확인할 때까지 기다리지 않는다고 명시한다. API에서 Pod가 사라졌더라도 원래 노드의 프로세스가 계속 쓰고 있을 수 있다. StatefulSet의 고유 정체성이 동시에 두 프로세스에 부여되면 split-brain과 데이터 손실이 생길 수 있다.

따라서 먼저 노드/스토리지 제어면의 상태를 확인한다. 원래 인스턴스가 더는 쓰지 못하도록 **확실히 차단(fencing)**하거나 종료를 확인한 뒤 교체를 진행한다. 어떤 fencing이 가능한지는 클라우드 인스턴스, 네트워크, 스토리지 제품에 달려 있다. 확실하지 않으면 강제 삭제보다 복구 지연을 택하고 스토리지 운영자와 조정해야 한다.

### C. PV가 손상되거나 zone 전체를 잃음

같은 PVC 이름을 유지하는 것만으로 다른 zone에 데이터가 생기지 않는다. 스토리지의 zone 간 복제, 애플리케이션 복제본, 또는 다른 위치에 보관한 백업 중 무엇으로 재구성할지 결정해야 한다. 복구 시에는 기존 PVC/PV를 **삭제하기 전에** reclaim policy와 백업/스냅샷의 유효성을 확인한다. “새 PVC를 만들면 기존 데이터가 따라온다”는 가정은 위험하다.

| 증상 | 먼저 볼 것 | 피할 조치 |
| --- | --- | --- |
| PVC Pending | StorageClass, 프로비저너, 용량, `WaitForFirstConsumer` | PVC 반복 삭제 |
| Pod Pending, PVC Bound | 스케줄 이벤트, PV nodeAffinity, zone | 임의 nodeName 지정 |
| `Multi-Attach` 또는 마운트 실패 | 이전 Pod/노드 종료, CSI attach 상태 | 생존 확인 없는 force delete |
| Pod Ready, 데이터 오류 | 앱 복구 로그, 백업 기준점, 데이터 검증 | Ready만 보고 정상 판정 |

## 5. 보존·백업·스냅샷을 분리한다

`Retain`은 운영자가 실수로 워크로드를 지웠을 때 같은 PVC를 다시 붙일 여지를 준다. 하지만 삭제·손상·랜섬웨어·zone 장애에 대비한 **별도 복사본**이 아니다. PV reclaim policy `Retain` 역시 PVC 해제 뒤 실제 스토리지를 자동 재사용 가능한 상태로 만드는 것은 아니다. 관리자 재바인딩과 데이터 정리 절차가 필요하다.

CSI VolumeSnapshot을 사용한다면 세 가지 조건을 별도로 확인한다.

1. 클러스터에 snapshot API/컨트롤러와 CSI 드라이버의 snapshot 지원이 설치되어 있는가?
2. 요청한 `VolumeSnapshot`이 준비됐고, 복원할 새 PVC를 실제로 만들 수 있는가?
3. 애플리케이션이 그 시점의 데이터를 복구할 수 있는가? 파일시스템 수준 시점 복사와 DB 트랜잭션의 일관성은 같은 개념이 아니다.

예를 들어 다음은 **개념 예시**다. `snapshotClassName`과 스토리지 클래스, 스냅샷 지원 여부는 환경마다 다르다.

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: store-0-checkpoint
spec:
  volumeSnapshotClassName: example-snapshot-class
  source:
    persistentVolumeClaimName: data-store-0
```

```bash
kubectl get volumesnapshot store-0-checkpoint -o yaml
kubectl get volumesnapshotcontent
```

스냅샷 객체가 존재한다는 사실과 애플리케이션이 복구 가능하다는 사실을 구분한다. 데이터베이스라면 제품이 제공하는 온라인 백업/체크포인트 절차를 따르고, 운영 부하를 고려해 **새 네임스페이스나 격리된 환경에서 복원 후 읽기 검증**까지 자동화한다. 서로 다른 PVC의 스냅샷을 순서대로 뜨면 동일한 논리 시점이라고 보장할 수 없으므로 분산 시스템에는 별도의 일관성 프로토콜이 필요하다.

복구 목표도 미리 숫자로 적는다. “마지막 검증된 백업이 언제인가(RPO)”와 “복원·재생·트래픽 전환에 얼마나 걸리는가(RTO)”는 PVC 보존 설정만 보고 정할 수 없다.

## 6. 스테이징에서 검증할 최소 실험

운영 데이터가 아닌 **별도 스테이징 네임스페이스**에서 다음 순서로 실험한다. 아래 삭제 명령은 테스트 리소스에만 사용한다.

1. 예시를 클러스터의 StorageClass로 적용하고 `store-0`, `data-store-0`, 연결된 PV가 생성되는지 확인한다.
2. 마운트 경로에 테스트 마커를 기록하고 내용을 읽는다.
3. Pod만 삭제해 재생성한 뒤 **Pod UID는 바뀌고 PVC 이름·PV 바인딩과 마커 내용은 유지**되는지 확인한다.
4. StatefulSet을 삭제한 뒤 PVC가 남는지 확인한다. PVC를 삭제하지 않는다.
5. 복원 절차가 있다면 별도 PVC/Pod로 복원해 데이터를 읽고, 원본과 비교한다.
6. 스토리지 접근 불능 상황을 테스트할 수 있다면 예상한 이벤트와 경보, 복구 시간을 기록한다. 살아 있는 원본을 fencing하지 않은 강제 교체 실험은 하지 않는다.

```bash
kubectl get pod store-0 -o jsonpath='{.metadata.uid}{"\n"}'
kubectl get pvc data-store-0 -o jsonpath='{.spec.volumeName}{"\n"}'
kubectl exec store-0 -- sh -c 'printf "stage-check\n" > /usr/share/nginx/html/check.txt'
kubectl exec store-0 -- cat /usr/share/nginx/html/check.txt
# 스테이징에서만: Pod 재생성과 데이터 유지 확인
kubectl delete pod store-0
kubectl rollout status statefulset/store
kubectl exec store-0 -- cat /usr/share/nginx/html/check.txt
```

마커 실험은 **Pod 재생성 시 같은 볼륨이 재사용됨**을 보여준다. 데이터베이스의 장애 일관성이나 원격 zone 복구를 증명하지 않는다. 그런 주장은 각각의 장애 주입·백업 복원 실험으로 검증해야 한다.

## 운영 체크리스트

- StatefulSet의 `volumeClaimTemplates`, PVC retention 두 조건, PV reclaim policy를 각각 기록했다.
- StorageClass의 `volumeBindingMode`, 허용 zone, CSI 드라이버의 접근 모드/스냅샷 지원을 확인했다.
- Pod 재생성과 노드 장애를 구분하고, 강제 삭제 전 원본 fencing 절차를 정의했다.
- 백업을 다른 장애 영역에 보관하고, 새 환경에서 복원·읽기 검증을 정기적으로 수행한다.
- `Pending`·attach 실패·복원 실패의 이벤트와 처리 시간을 수집한다.

결론은 단순하다. StatefulSet은 **같은 이름과 같은 PVC를 다시 사용하도록 조정**한다. 데이터의 복제, 기존 작성자의 종료, 파일·트랜잭션 일관성, 백업 복구는 각각 스토리지와 애플리케이션 운영 설계의 책임이다.

## 근거 자료

- [Kubernetes: StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes: Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes: Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Kubernetes: Volume Snapshots](https://kubernetes.io/docs/concepts/storage/volume-snapshots/)
- [Kubernetes: Force Delete StatefulSet Pods](https://kubernetes.io/docs/tasks/run-application/force-delete-stateful-set-pod/)
