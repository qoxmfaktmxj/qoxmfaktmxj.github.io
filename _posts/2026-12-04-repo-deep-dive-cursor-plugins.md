---
layout: post
title: "Repo Deep Dive: cursor/plugins — Cursor 플러그인이 기능을 묶고 실행하는 방식"
date: 2026-12-04 07:11:13 +0900
categories: [github-repo-analysis]
repo: cursor/plugins
trending_rank: 5
trending_period: daily
trending_checked_at: 2026-12-04 07:10:24 +0900
trending_url: https://github.com/trending?since=daily
---

2026년 12월 4일 07:10 KST에 확인한 GitHub Trending 일간 전체 언어 목록에서 `cursor/plugins`는 5위였다. **이 순위는 저장소 선정 시점의 스냅샷이며, 글 발행 시점이나 현재의 실시간 순위가 아니다.** 아래 설명은 저장소 README, 실제 플러그인 선언, 각 플러그인의 사용 안내와 구현 파일을 대조한 것이다. 이 글을 위해 Cursor 클라이언트에서 플러그인을 설치하거나 외부 서비스에 연결해 실행한 것은 아니다.

## 1. 프로젝트 소개

`cursor/plugins`는 Cursor에서 사용할 플러그인을 모아 공개한 마켓플레이스 저장소다. Cursor 팀이 만든 개발 도구뿐 아니라 개별 작성자가 만든 플러그인도 함께 들어 있다. 루트 README는 각 플러그인의 이름, 작성자, 범주와 역할을 소개하고, 마켓플레이스 선언은 어떤 이름이 어느 플러그인 소스를 가리키는지 연결한다. 따라서 저장소 전체가 하나의 실행 프로그램인 것은 아니다. 사용자는 코드 리뷰, 학습 워크플로, 반복 개발, GitHub 같은 외부 서비스 연결 등 필요한 기능을 골라 Cursor 작업 환경에 추가한다.

플러그인의 내용도 단일 형식으로 제한되지 않는다. 예를 들어 `create-plugin`은 새 플러그인 제작과 제출 전 검토를 안내하는 스킬과 규칙·에이전트를 제공한다. `ralph-loop`는 스킬에 더해 에이전트 응답과 턴 종료 시점에 작동하는 훅을 포함한다. `github` 플러그인은 원격 MCP 서버 연결을 선언한다. 같은 “플러그인 설치”라는 입구를 통하지만, 설치 후 사용자가 얻게 되는 것은 지침, 자동 동작, 외부 도구 연결 중 무엇을 담았는지에 따라 다르다.

## 2. 해결하려는 문제

코딩 에이전트에 새 작업 방식을 도입할 때 지침 문서만 복사하면 호출 방법, 적용 시점, 필요한 도구 연결, 배포 메타데이터가 흩어지기 쉽다. 팀마다 같은 설명을 다시 작성하면 버전과 경로가 달라져 어떤 구성이 실제로 설치되는지도 불분명해진다. 이 저장소는 플러그인별 선언과 마켓플레이스 등록을 결합해 발견과 설치의 단위를 명확히 한다. 설치할 이름은 마켓플레이스가 소스와 연결하고, 플러그인 선언은 포함할 구성 요소와 필요한 입력을 지정한다.

이는 모든 플러그인을 동일하게 실행한다는 의미는 아니다. `ralph-loop`의 반복은 스킬 설명만으로 발생하지 않는다. 실제 훅 설정은 `afterAgentResponse`와 `stop` 시점을 연결하고, 셸 스크립트는 작업 상태를 읽어 다음 턴에 보낼 메시지를 만든다. 반대로 `github` 플러그인은 반복 훅이 아니라 HTTP MCP 서버 주소와 인증 헤더를 선언한다. 이 차이를 이해하면 설치 이후 무엇이 자동으로 일어나며 무엇은 사용자 요청이나 별도 인증이 필요한지 구분할 수 있다.

## 3. 주요 기능

**플러그인 발견과 구성 요소 묶음.** 마켓플레이스의 각 항목은 이름과 소스 위치를 연결한다. 개별 플러그인 선언에는 표시 이름, 설명, 작성자와 함께 스킬·규칙·에이전트·훅 또는 MCP 구성에 대한 경로가 들어갈 수 있다. 입력은 설치하려는 플러그인 이름이고, 설치 뒤 이용 가능한 결과는 그 플러그인이 실제로 선언한 구성 요소다. 예컨대 `create-plugin`은 플러그인을 만들 때 필요한 이름·목적·구성 요소·저장소 유형을 입력으로 받아 선언과 문서가 갖춰진 초안을 만들도록 안내한다. 이어 `review-plugin-submission`은 선언의 JSON 유효성, 경로, 메타데이터, 마켓플레이스 등록 등을 점검하고 통과 여부와 수정 목록을 내도록 정의돼 있다. 검토 스킬의 존재가 실제 제출이나 승인까지 자동으로 보장하지는 않는다.

**턴을 이어가는 반복 작업.** `ralph-loop` 스킬은 원래 작업 프롬프트, 최대 반복 횟수, 완료 문구를 상태에 기록한다. 응답 후 훅은 `<promise>완료문구</promise>`가 응답에 있는지 검사하고, 턴 종료 훅은 완료 표시 또는 반복 상한을 확인한다. 아직 끝나지 않았다면 같은 원래 프롬프트를 `followup_message`로 되돌려 다음 반복을 시작한다. 입력은 작업과 중단 조건이고, 출력은 다음 턴 요청 또는 루프 종료다. 이 방식은 이전 작업 결과를 다시 보며 시험·수정할 수 있지만, 완료 문구 자체가 테스트 성공이나 품질 검증을 대신하지는 않는다.

**서비스 연결.** `github` 플러그인 선언은 GitHub 개인 액세스 토큰을 필수 변수로 요구한다. MCP 설정은 이를 인증 헤더에 넣어 `https://api.githubcopilot.com/mcp/`의 HTTP 서버에 연결하도록 지정한다. 입력은 사용자가 부여한 토큰과 에이전트의 도구 요청이며, 실제로 가능한 저장소·이슈·PR 작업은 연결 상태와 토큰 권한에 좌우된다. 저장소의 선언만으로 모든 GitHub 작업이 성공한다거나 특정 권한이 자동 부여된다고 해석할 수 없다.

## 4. 사용 방법과 동작 흐름

먼저 Cursor에서 플러그인 설치 기능을 사용할 수 있어야 한다. 개별 README가 안내하는 설치 예시는 Cursor 입력창에서 `/add-plugin ralph-loop` 또는 `/add-plugin create-plugin`을 실행하는 것이다. 이후 수행할 작업을 자연어로 요청하며, 각 플러그인의 스킬이 요구하는 입력을 함께 준다. 저장소를 `git clone`하는 것은 소스 검토 방법이지, 이 문서에서 확인한 Cursor 클라이언트 설치 명령을 대체하는 절차는 아니다.

반복 개발의 최소 예시는 README에 실린 형태처럼 “할 일 REST API를 구현하고 CRUD·검증·테스트를 완료한 뒤 `COMPLETE`를 출력하라”는 작업에 `--completion-promise "COMPLETE" --max-iterations 50`을 붙여 Ralph Loop 시작을 요청하는 것이다. 스킬은 작업 상태에 첫 반복 번호와 원래 프롬프트를 저장한다. 에이전트가 응답할 때 완료 문구가 정확히 맞으면 응답 훅이 완료 표시를 남긴다. 아니라면 종료 훅이 반복 상한을 확인하고 원래 프롬프트를 다시 보내며 반복 번호를 올린다. 따라서 결과를 읽을 때는 마지막 응답뿐 아니라 실제 테스트 결과와 반복이 완료 문구·상한·취소 중 어떤 조건으로 멈췄는지를 확인해야 한다. README도 무한 반복을 피하기 위해 상한 지정과 검증 가능한 완료 기준을 권한다.

새 플러그인을 만드는 경우에는 `create-plugin` 설치 후 이름, 목적, 대상 사용자, 포함할 구성 요소를 주고 `create-plugin-scaffold` 작업을 요청할 수 있다. 스킬 문서는 별도 위치를 지정하지 않으면 로컬 플러그인 위치에 초안을 만들고, 마켓플레이스 저장소를 대상으로 하는 경우 등록 항목까지 추가하도록 안내한다. 초안이 만들어졌다면 `review-plugin-submission`으로 선언·구성 요소 메타데이터·문서의 점검 결과와 우선순위별 수정 사항을 받는다. 여기서 구분할 점이 있다. `create-plugin` README에는 `/create-plugin` 명령이 소개되지만, 이번에 확인한 저장소 내용에는 그 명령 구현 파일이 보이지 않았다. 따라서 이 글은 해당 명령의 실행 가능성을 보장하지 않고, 실제 파일이 있는 스킬의 절차를 기준으로 설명한다.

## 5. 활용 사례

**검증 가능한 개발 작업을 여러 턴에 걸쳐 처리.** `ralph-loop` README는 CRUD API 구현과 테스트처럼 완료 조건이 명확한 작업을 예로 든다. 실패한 테스트를 보고 코드를 다시 고치는 반복에 적합하지만, 결과 판단이 모호한 작업에는 적합하지 않다고 명시한다. `--max-iterations`는 반복 횟수의 상한이지 일정 횟수 내 성공을 보장하는 설정이 아니다.

**팀 내부 플러그인 초안 검토.** `create-plugin`의 두 스킬을 차례로 사용하면 요구한 기능을 담는 초안을 만들고, 제출 전에 선언과 참조 경로가 서로 맞는지 점검할 수 있다. 특히 마켓플레이스에 등록한 이름과 실제 소스가 어긋났는지, 스킬 메타데이터가 빠졌는지 확인하는 용도다. 이는 코드 품질·보안 심사를 모두 대체하는 검증이 아니라 저장소가 명시한 플러그인 구성 검토다.

**GitHub 작업용 도구 연결.** 저장소의 `github` 플러그인은 저장소·이슈·PR·Actions 관리를 목표로 설명된다. 사용자가 필요한 범위의 토큰을 제공하고 서버 연결이 성립했을 때 에이전트가 해당 MCP 도구를 호출하는 시나리오다. 반면 지침 중심 플러그인인 `create-plugin`은 외부 GitHub API 연결 없이도 플러그인 구성 초안을 안내한다. 두 사례는 같은 마켓플레이스에서 설치하더라도 필요한 자격 정보와 실행 경로가 다름을 보여 준다.

## 6. 참고 자료

- [Cursor plugins 저장소와 README](https://github.com/cursor/plugins) — 프로젝트 범위, 플러그인 목록과 작성자
- [마켓플레이스 선언](https://github.com/cursor/plugins/blob/main/.cursor-plugin/marketplace.json) — 설치 이름과 소스의 연결
- [Create Plugin 사용 안내](https://github.com/cursor/plugins/blob/main/create-plugin/README.md), [초안 제작 스킬](https://github.com/cursor/plugins/blob/main/create-plugin/skills/create-plugin-scaffold/SKILL.md), [제출 전 검토 스킬](https://github.com/cursor/plugins/blob/main/create-plugin/skills/review-plugin-submission/SKILL.md) — 입력과 점검 범위
- [Ralph Loop 사용 안내](https://github.com/cursor/plugins/blob/main/ralph-loop/README.md), [시작 스킬](https://github.com/cursor/plugins/blob/main/ralph-loop/skills/ralph-loop/SKILL.md), [훅 설정](https://github.com/cursor/plugins/blob/main/ralph-loop/hooks/hooks.json) — 반복 조건과 동작 시점
- [GitHub 플러그인 선언](https://github.com/cursor/plugins/blob/main/third_party/github/.cursor-plugin/plugin.json) 및 [MCP 연결 설정](https://github.com/cursor/plugins/blob/main/third_party/github/mcp.json) — 필수 변수와 서버 연결 방식
