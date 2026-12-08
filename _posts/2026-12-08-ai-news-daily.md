---
layout: post
title: "2026년 12월 8일 AI 뉴스: 자체 AKS 에이전트, AgentCore 인증·정책, HyperPod 운영 화면"
date: 2026-12-08 11:30:00 +0900
categories: [ai-daily-news]
tags: [ai, news, agents, azure, aws, foundry, agentcore, mcp, kubernetes, sagemaker, security, operations]
permalink: /ai-daily-news/2026/12/08/ai-news-daily.html
---

# AI Daily News | 2026년 12월 8일

**확인 시점: 2026년 12월 8일 11:30 KST.** 오늘은 한국 시간 전날 밤부터 오늘 아침 사이 공개된 공식 발표를 중심으로 읽는다. Microsoft Foundry의 자체 AKS 호스팅 에이전트 공개 미리보기와 AWS의 AgentCore Gateway 다중 인증·Policy 가드레일·SageMaker HyperPod Studio 운영 화면을 묶었다. 발행일이 12월 7일 UTC인 글을 12월 8일 KST 뉴스로 다루며, 이 글의 날짜를 공급사 발표 날짜로 바꾸어 말하지 않는다. 웹 검색 API는 키가 없어 실패했지만 [Microsoft Foundry 개발자 블로그](https://devblogs.microsoft.com/foundry/), [AWS AI 공식 RSS](https://aws.amazon.com/blogs/machine-learning/feed/), [OpenAI News](https://openai.com/news/), [GitHub Changelog RSS](https://github.blog/changelog/feed/), [Google Developers Blog](https://developers.googleblog.com/)를 직접 열어 최신 항목과 원문을 확인했다. AWS 페이지는 본문 추출이 어려운 경우가 있어, 날짜와 본문이 함께 실린 AWS 공식 RSS를 대조했다. **공급사의 기능 설명과 아래 운영 설계 제안은 구별한다.**

**오늘의 한 줄:** 에이전트 운영의 경쟁 축은 ‘모델이 얼마나 똑똑한가’만이 아니다. **실행 위치, 자격증명의 주체, 도구 호출 전후의 정책 판정, 훈련·배포 작업의 관측 가능성**이 한 요청의 성공과 사고 범위를 결정한다.

## 빠른 판독: 무엇이 새로 발표됐나

| 공식 발표 | 확인된 변화 | 즉시 주의할 범위 | 실무 질문 |
| --- | --- | --- | --- |
| [Microsoft Foundry: 자체 AKS에 Hosted agents](https://devblogs.microsoft.com/foundry/hosted-agents-on-your-own-aks-public-preview/) · 12월 7일 | Foundry가 에이전트를 관리·호출하되 실행 컴퓨트는 고객 AKS에 둔다. 동일 API·`azd` 흐름·엔드포인트를 사용한다. | **Public preview**. 컨테이너 이미지를 배포하며 소스 코드 배포·메모리 스냅샷은 지원하지 않는다. 클러스터·네트워크·용량은 고객 책임이다. | 관리형 제어면의 편의와 고객 운영 클러스터의 책임을 어디에서 나눌 것인가? |
| [AWS: AgentCore Gateway 다중 서비스 인증](https://aws.amazon.com/blogs/machine-learning/unify-multi-service-authentication-for-ai-agents-with-agentcore-gateway/) · 12월 7일 | 하나의 MCP 엔드포인트 아래 GitHub 사용자 OAuth(3LO), CI/CD 기계 OAuth(2LO), 내부 IAM 서명을 각 대상에 적용한다. | Gateway가 자격증명을 붙이는 것과 **백엔드가 액션별 scope를 검사하는 것**은 다르다. 예제의 단일 CI/CD scope는 운영 권장 구성이 아니다. | 어떤 행위가 개인 권한으로, 어떤 행위가 서비스 권한으로 실행되는가? |
| [AWS: AgentCore Policy의 Guardrails](https://aws.amazon.com/blogs/machine-learning/enforce-content-safety-with-guardrails-with-policy-in-amazon-bedrock-agentcore/) · 12월 7일 | Gateway 경계에서 입력과 도구 결과를 평가해 콘텐츠 필터·프롬프트 보안·민감정보 정책을 적용한다. | 입력 거부는 백엔드 실행 전, 출력 억제는 **백엔드 실행 후**다. MCP 거부가 HTTP 200 속 JSON-RPC 오류로 전달될 수 있다. | ‘정책이 막았다’를 비용·외부 부작용·노출 방지 가운데 무엇으로 측정할 것인가? |
| [AWS: HyperPod EKS를 Studio에서 운영](https://aws.amazon.com/blogs/machine-learning/introducing-training-model-deployment-and-observability-capabilities-for-sagemaker-hyperpod-eks-in-sagemaker-studio/) · 12월 7일 | PyTorch·Ray 훈련 제출, 모델 배포, 메트릭·이벤트·로그 확인, 작업 우선순위를 Studio 화면으로 모았다. | HyperPod **EKS 오케스트레이션** 클러스터와 관련 operator·add-on·Studio 연결이 전제다. 모든 Kubernetes·Slurm 클러스터의 범용 화면은 아니다. | 폼이 쉬워진 만큼 권한·YAML·GPU 할당의 검토는 누가 책임지는가? |

네 발표가 같은 제품이라는 뜻은 아니다. Microsoft의 ‘컴퓨트 배치’와 AWS의 ‘도구 인증·정책’ 및 ‘ML 클러스터 운영 경험’은 서로 다른 계층의 변화다. 서로 교체 가능한 기능이라기보다, 실제 에이전트·모델 시스템을 만들 때 동시에 답해야 하는 질문을 드러낸다. 또한 공급사 자료의 데모, 사용 조건, 예시 코드, 미리보기 표시는 일반 제공 SLA나 모든 워크로드의 성능 보증이 아니다.

## 배경: 에이전트 플랫폼을 하나의 화면으로 비교하면 놓치는 것

AI 에이전트의 사용자는 ‘한 번 질문하고 한 번 답을 받는다’고 느낄 수 있지만, 운영자는 적어도 네 개의 별도 경계를 본다. 첫째, 코드가 **어디에서 실행되는가**. 둘째, 도구가 외부 API를 부를 때 **누구의 권한으로 행동하는가**. 셋째, 요청과 결과가 정책에 맞는지 **어느 단계에서 판단하는가**. 넷째, 작업이 실패하거나 지연될 때 **어떤 원본 신호로 진단하는가**. 오늘 발표는 각 경계를 다른 각도에서 만진다.

실행 위치를 옮긴다고 자격증명 주체가 자동으로 바뀌지는 않는다. Foundry 에이전트를 자체 AKS에 두어도 그 에이전트가 GitHub에 접근하는 방식은 별도로 설계해야 한다. 반대로 AgentCore Gateway에 자격증명을 맡겨도 그 모델이 자신의 클러스터에 있어야 한다는 요구를 충족하는 것은 아니다. Guardrails가 위험한 출력을 사용자에게 전달하지 않았더라도 백엔드가 이미 데이터를 읽거나 썼다면 부작용을 되돌릴 수 없다. HyperPod Studio에서 메트릭을 쉽게 본다고 해서 장애 대응·권한 통제가 자동으로 완성되는 것도 아니다.

업계 발표에는 ‘하나의 UI’, ‘하나의 엔드포인트’, ‘관리를 맡긴다’는 표현이 반복된다. 이것은 개발자 경험을 줄이는 가치가 있지만 책임의 소멸이 아니다. 연결 지점이 줄수록 그 지점에 권한·로깅·장애가 집중된다. 운영 설계는 기능 목록보다 **통제면(control plane), 데이터면(data plane), 권한면(identity plane), 관측면(observability plane)**을 분리해 읽는 편이 정확하다. 아래 해설은 각 공급사의 원문이 확인해 준 사실에서 출발해, 제품에 적용할 때의 조건부 결론을 제시한다.

## Top News 1 — Microsoft: Foundry hosted agent의 컴퓨트를 고객 AKS로

### 발표의 정확한 범위

[Microsoft 원문](https://devblogs.microsoft.com/foundry/hosted-agents-on-your-own-aks-public-preview/)은 Foundry Agent Service의 hosted agents를 고객이 운영하는 Azure Kubernetes Service 클러스터에 배포하는 **public preview**라고 명시한다. Foundry가 에이전트 관리·호출 API와 라우팅을 맡고, 고객의 AKS가 실행 컴퓨트를 제공한다. 별도 에이전트 제품으로 분리된 것이 아니므로 기존의 API, `azd` 흐름, 엔드포인트를 이어서 사용한다. 자체 AKS가 필요하지 않은 조직은 완전 관리형 호스팅을 쓰면 클러스터 자체를 운영하지 않아도 된다고 원문은 비교한다.

세션마다 전용 pod가 생기고, pod는 경량 VM 격리 방식인 AKS pod sandboxing 위에서 전용 agent node pool을 사용한다. 이 구조를 ‘세션별 격리 경계가 존재한다’고 읽을 수는 있지만, 곧바로 모든 데이터·네트워크·스토리지가 고객 경계 밖으로 나가지 않는다는 뜻으로 확대하면 안 된다. 모델 호출, 이미지 저장소, 로그, 외부 도구, 관리 API 등의 경로는 별도 확인해야 한다. ‘내 AKS에서 실행’은 실행 컴퓨트에 관한 진술이며 전체 데이터 흐름의 단일 증명은 아니다.

Microsoft가 관리하는 영역은 Foundry Agent Service와 API, Foundry 관리 구성요소의 배포·업데이트, 오케스트레이션과 인증된 호출 라우팅, Foundry 서비스 상태다. 고객이 관리하는 영역은 AKS 클러스터·node pool·버전·node image, VNet·DNS·경로·방화벽·private endpoint, managed identity·role assignment·storage·Azure Container Registry, 에이전트 코드·이미지·용량·모니터링이다. 따라서 지원 요청을 할 때에도 장애가 ‘Foundry 요청 수락 전’, ‘AKS 스케줄링 중’, ‘pod 실행 후 외부 의존성 호출 중’ 어느 위치인지 분류해야 한다.

미리보기의 제한은 의사결정에 중요하다. 배포 단위는 **소스 코드가 아니라 컨테이너 이미지**다. **메모리 스냅샷이 지원되지 않는다.** 동시성은 정해진 세션 제한보다 **node pool 용량**에 의해 결정된다. 제품 설명에서 ‘관리형 에이전트’라는 단어만 보고 무제한 동시 처리 또는 자동 용량 확보를 기대하면 안 된다. 부하 시험에서 최소·최대 node 수, 세션당 리소스 요구, cold start, image pull, 외부 모델 호출 지연을 함께 봐야 한다.

### 시작 조건이 곧 운영 범위를 드러낸다

원문이 제시한 AKS 조건은 Standard tier, Kubernetes 1.31 이상, Azure CNI Overlay 또는 Pod Subnet, network policy, OIDC issuer와 Workload Identity, Kata VM isolation이 적용된 전용 Azure Linux node pool이다. 단순히 AKS 클러스터 하나가 존재한다는 것으로는 충분하지 않다. Azure portal에서 Foundry 리소스 생성 시 `Connected AKS cluster (preview)`를 선택하거나, `AZD_ALPHA_ENABLE_AGENTS_BYO_AKS=true`를 설정해 `azd provision`을 수행한다. 이후 `azd deploy`로 이미지를 배포하고 모델 접근 권한을 부여한 뒤 `azd ai agent invoke`로 호출한다. 샘플의 제한 미리보기 문구와 실제 구독 활성화 상태가 다를 수 있어, 활성화 오류가 나오면 샘플 저장소 이슈 경로를 확인하라고 Microsoft는 안내한다.

원문은 AKS Run Command 경로에서 추가 역할이 필요할 수 있다는 구체적 함정도 적었다. 호스팅 관리 identity에 `Azure Kubernetes Service Cluster Admin Role`과 `Azure Kubernetes Service RBAC Cluster Admin`을 추가해야 하는 경우다. Kubernetes RBAC라면 두 번째 역할 대신 cluster-admin 바인딩을 쓸 수 있다고 설명한다. 이것은 ‘권한을 무조건 넓게 주라’는 일반 원칙이 아니다. **해당 설치 경로에서 왜 그 권한이 필요한지**, 설치·업데이트 뒤에도 유지해야 하는지, 누가 부여·회수하는지 별도 검토해야 한다. 실패 리소스 삭제·purge나 namespace 삭제에 관한 원문의 복구 안내 역시 다른 Foundry 리소스가 그 클러스터를 사용하지 않는 경우 등 전제조건을 확인한 뒤 적용해야 한다.

비용도 둘로 나뉜다. AKS의 컴퓨트·스토리지·네트워크는 배포한 날부터 일반 Azure 요금으로 과금된다. Foundry hosted agent 자체의 별도 요금은 미리보기 시작 시점에는 청구되지 않지만 **public preview 기간 중 청구가 시작될 예정**이며 사전 가격 발표가 있다고 원문은 말한다. 이를 ‘GA 전까지 무료’라고 요약하면 잘못이다. PoC 예산에는 node pool의 유휴 비용, 로그 저장, 이미지 배포, 네트워크 egress, 모델 호출 비용을 별도로 계산해야 한다. Foundry 별도 요금이 아직 없다는 사실은 전체 운영비가 0이라는 뜻이 아니다.

### 개발자에게 의미: 배포 추상화 뒤의 실제 계약

자체 AKS 요구가 있는 팀에는 운영 위치 선택지가 늘었다. 기존에는 관리형 환경에 코드를 넣거나, 에이전트 관리·라우팅 자체를 직접 구축하는 쪽으로 양분되기 쉬웠다. 이제 Foundry API의 생산성 일부를 쓰면서도 실행 컴퓨트는 조직의 클러스터에 둘 수 있다. 다만 어떤 데이터가 어디에 저장·전송되는지는 이 기능의 이름이 아니라 데이터 흐름도와 실제 네트워크 로그로 검증해야 한다. 특히 프롬프트, 도구 응답, 세션 메타데이터, 컨테이너 로그, 모델 입력의 흐름은 서로 다를 수 있다.

CI/CD 파이프라인은 ‘소스 코드 → 이미지 빌드 → 레지스트리 → Foundry 배포 → AKS 실행’으로 표현한다. 이미지 digest를 릴리스 식별자로 고정하고, 호출 응답과 pod 로그에 동일 릴리스 ID를 남기면 장애 때 실제 실행 버전을 찾을 수 있다. `latest` 태그만으로 배포하면 이미지 캐시와 재배포 시점 때문에 디버깅이 어려워진다. image scanning, 서명·프로비넌스, 최소 권한, SBOM 여부는 조직의 표준에 맞춘다. Foundry가 관리 구성요소를 업데이트해도 고객 이미지의 취약점은 고객 책임이라는 책임표와 일치한다.

세션별 pod 격리에도 공유 자원은 있다. node pool의 GPU·CPU·메모리, 클러스터 DNS, outbound NAT, ACR, 모델 endpoint의 rate limit이 대표적이다. 한 테넌트의 세션 폭증이 다른 테넌트의 스케줄링을 지연시키지 않으려면 namespace·quota·priority·노드 증설 정책과 요청 단위 budget을 함께 정해야 한다. AKS pod sandboxing은 pod 간 경계를 강화하지만 자원 고갈·외부 API 할당량 고갈을 자동으로 해결하지 않는다.

### 운영 포인트: 검증할 최소 시나리오

1. **호출 경로:** 정상 요청이 Foundry 인증, 관리 경로, AKS pod 생성, 모델·도구 접근, 응답 반환까지 어떤 trace ID로 연결되는지 확인한다. 성공률 하나만 보면 어느 구간이 느려졌는지 알 수 없다.
2. **용량:** 동시 세션을 늘리면서 pod pending, image pull, cold start, CPU·메모리 압박, node autoscaling 시간을 따로 기록한다. 평균 응답시간만 보면 대기열 꼬리가 가려진다.
3. **권한:** agent identity가 모델·스토리지·레지스트리에 필요한 범위만 갖는지, 설치용 관리 identity와 런타임 identity를 혼동하지 않는지 확인한다.
4. **네트워크:** private endpoint와 DNS, 방화벽 정책, 모델 API로의 egress, 장애 시 재시도 동작을 확인한다. 네트워크 단절이 ‘모델 품질 문제’로 기록되지 않게 한다.
5. **롤백:** 이미지 digest별로 이전 버전을 재배포하고 실제 신규 세션이 그 버전을 사용하는지 확인한다. 이미 실행 중인 세션의 처리 정책은 별도로 정한다.
6. **비용:** AKS와 Foundry 청구 항목, 외부 모델 비용을 같은 작업 ID로 연결한다. 미리보기 가격 변화가 생길 때 총원가 계산을 갱신한다.

## Top News 2 — AWS AgentCore Gateway: MCP 하나로 연결해도 권한은 셋

### 3LO·2LO·IAM을 같은 것으로 취급하지 말아야 한다

[AWS 공식 글](https://aws.amazon.com/blogs/machine-learning/unify-multi-service-authentication-for-ai-agents-with-agentcore-gateway/)의 예시는 하나의 에이전트가 GitHub에서 사용자 명의로 일하고, 내부 CI/CD 빌드를 실행하고, AWS 내부 MCP 서버를 호출하는 상황이다. AgentCore Gateway는 이 대상들의 도구 스키마를 하나의 MCP endpoint에서 발견하게 한다. 연결 뒤 백엔드별 자격증명은 AgentCore Identity가 저장·갱신하고 Gateway가 해당 대상에 붙여 전달한다. 에이전트 코드가 각 토큰을 직접 보유하지 않는다는 것이 개발자 경험의 핵심이다.

**3LO(authorization code)**는 사람의 GitHub 권한으로 작동한다. 처음에는 브라우저 동의가 필요하고, 동의한 뒤에는 저장된 토큰과 갱신 토큰으로 후속 호출이 진행될 수 있다. 즉 ‘한 번 동의’가 매번 사람의 승인을 뜻하지 않는다. 행위의 귀속이 사용자에게 있는 만큼 사용자별 권한·동의 범위·회수 절차가 중요하다. **2LO(client credentials)**는 CI/CD가 사람을 구분하지 않아도 되는 기계 행위에 쓴다. 호출은 기계 client의 scope 안에서 실행되고 별도 사용자 동의가 없다. **IAM**은 내부 MCP 서버 호출을 Gateway 서비스 역할로 서명한다. 세 방식이 단일 MCP 카탈로그에서 보이더라도 권한의 원천과 사고 범위는 완전히 다르다.

Gateway에 들어오는 호출도 인증이 필요하다. AWS 예시는 Cognito user pool의 JWT authorizer를 사용하며, 에이전트가 MCP 호출에 Bearer 토큰을 실어 보낸다. Gateway는 먼저 이 토큰을 검증한 뒤 outbound 대상의 자격증명을 해결한다. inbound 로그인과 outbound GitHub·CI/CD·IAM 인증을 같은 ‘에이전트 토큰’으로 뭉개면 장애와 감사 모두 어려워진다. 운영 기록에는 caller identity, target, tool action, outbound principal 유형, 정책 판정, 백엔드 결과를 분리해야 한다.

3LO 동의 링크를 MCP 클라이언트에 전달하는 경로는 프로토콜 버전 조건을 가진다. AWS는 Gateway가 **MCP 2025-11-25**를 지원해야 URL-mode elicitation으로 승인 URL을 반환할 수 있다고 설명한다. 버전이 맞지 않으면 단순히 ‘GitHub 연결이 안 된다’가 아니라 승인 링크가 표면화되지 않는 문제가 생긴다. 등록된 target이 있는 Gateway의 버전을 바꾸는 일은 재생성이 필요할 수 있고, `update-gateway`는 기존 구성을 대체하므로 현재 설정을 먼저 읽고 다시 전달해야 한다는 주의가 원문에 있다. 실무에서는 이 변경을 단순 토글이 아니라 구성 마이그레이션으로 취급한다.

### 인증은 권한 부여의 끝이 아니다

AWS 글의 가장 중요한 반례는 CI/CD 서버의 scope다. 예시의 `cicd-api/build` scope 하나로 `trigger_build`와 `get_build_status`가 모두 실행된다. Gateway가 2LO 토큰을 붙이고 AgentCore 실행 환경이 토큰을 검증했지만 **서로 다른 tool action에 scope를 대응시켜 제한하는 검사**는 없었다. AWS도 이 단일 scope 구성을 운영 권장 자세가 아니라고 명시한다. Gateway가 자격증명을 붙이는 기능을 ‘각 도구마다 최소 권한이 자동 적용된다’로 읽으면 위험하다.

권한의 두 이름을 구별해야 한다. `cicd-api/build`는 OAuth resource server에서 검사할 scope이고, `cicd-2lo-target___trigger_build`는 Gateway 정책에서 쓰는 MCP tool action이다. 이름이 다르고 검사 위치도 다르다. Gateway의 Cedar 정책으로 특정 action만 허용하더라도 백엔드가 광범위한 토큰으로 더 많은 API를 허용한다면 다른 진입 경로에서 권한이 남는다. 반대로 백엔드 scope만 세분화해도 Gateway가 불필요한 도구를 카탈로그에 노출하고 호출을 시도하게 하면 운영 표면이 넓어진다. 둘 다 필요하다.

예를 들어 빌드 시작은 repo·branch·environment별 허용 범위를 검사해야 하고, 상태 조회는 조회 범위를 별도로 제한할 수 있다. ‘빌드 시작’과 ‘프로덕션 배포’가 같은 기계 client에 묶여 있다면 에이전트가 의도치 않은 배포까지 실행할 가능성이 커진다. 사용자가 GitHub PR 생성에 동의했다고 CI/CD 프로덕션 배포까지 동의한 것은 아니다. 사용자 명의 행위와 기계 명의 행위를 하나의 자연어 지시에서 연속 수행할 때는 각 단계의 권한 주체와 승인 필요성을 UI에 드러내야 한다.

### 회수, 감사, 그리고 이미 본 정보

AWS 예시는 GitHub 사용자 토큰을 identity provider에서 회수한 뒤 새 `get_me` 도구 호출이 인증 오류로 실패하는 모습을 보인다. 하지만 이미 에이전트의 context window에 들어간 응답은 세션이 끝나기 전까지 남을 수 있다고 원문도 분명히 한다. **토큰 회수는 다음 백엔드 호출을 막는 조치이지 이미 읽은 내용을 지우는 조치가 아니다.** 세션 종료, 대화 보존·삭제, 출력 억제, 감사 경로는 별도로 설계해야 한다. IAM 정책 변경은 전파 지연도 고려해야 한다.

CloudTrail은 AWS 계정의 API 활동을 추적하고, Cognito의 `Token_POST` 같은 토큰 발급 사건을 볼 수 있다. 하지만 한 토큰 발급 로그만으로 어떤 프롬프트가 어떤 도구를 불러 어떤 데이터가 반환됐는지 재구성할 수 있는 것은 아니다. Gateway 로그, 백엔드 감사 로그, 에이전트 trace를 개인정보 최소 수집 원칙 아래 연계해야 한다. 유저 단위 attribution과 machine client attribution도 다르다. 2LO 호출에 사용자 이름이 보이지 않는다고 호출이 무책임한 것은 아니지만, 호출을 시작한 작업·사용자·승인 티켓을 애플리케이션에서 연결하지 않으면 사고 후 책임 추적이 어렵다.

### 개발자에게 의미: 도구 계약을 먼저 써야 한다

MCP는 도구 발견과 호출의 일관된 표면을 제공한다. 이것은 인증 체계까지 하나로 합치라는 뜻이 아니다. 각 tool에 대해 **행위(읽기/쓰기/삭제/배포), 권한 주체(사용자/서비스/역할), 범위(리포지터리/계정/환경), 승인 조건, 멱등성, 감사 키, 실패 시 보상 방법**을 표로 쓰는 것이 빠르다. 에이전트가 도구를 선택하기 전에 이 계약이 정해져 있어야 한다. 자연어로 ‘조심해서 사용’이라고 적어도 백엔드가 scope를 검사하지 않으면 강제력이 없다.

자동화된 세션에서 승인 링크가 반환되면 무작정 재시도하지 말고 상태를 `awaiting_user_consent`로 분류한다. 동의는 그 사용자에게 사적으로 보여야 하고, 인증 완료 전의 도구 호출은 멈춰야 한다. 반면 2LO·IAM 도구는 사람의 승인 없이 실행될 수 있으므로, 빌드·삭제·배포처럼 영향이 큰 작업은 조직 정책상 별도 승인 게이트를 둘 수 있다. OAuth 흐름의 ‘사용자 동의’와 업무 행위의 ‘프로덕션 변경 승인’은 같은 개념이 아니다.

### 운영 포인트: Gateway 통합 시험

| 시험 | 기대 관찰 | 실패 시 추정 가능한 층 |
| --- | --- | --- |
| 인증 토큰 없는 MCP 호출 | Gateway inbound에서 거부 | JWT authorizer 구성 또는 클라이언트 인증 누락 |
| 3LO 최초 GitHub 호출 | 동의 링크가 사용자에게 표시되고 해당 도구만 대기 | MCP 버전·elicitation 지원·OAuth callback |
| 3LO 동의 후 재호출 | 사용자 권한 내 GitHub 결과, token은 agent 코드에 노출되지 않음 | credential provider·사용자 권한·target 설정 |
| 3LO 회수 후 강제 새 조회 | 백엔드 호출 거부, 기존 context는 별도 관리 | 회수 전파·세션 캐시·백엔드 검증 |
| 2LO 허용 action과 금지 action | Gateway action 정책과 백엔드 scope가 각각 기대대로 거부 | Cedar 정책 또는 resource server scope 검사 |
| IAM 역할 제거 | 대상 MCP 서버로 새 호출 실패 | 서비스 역할 정책·대상 리소스 정책·전파 시간 |
| 동일 요청 재시도 | 외부 빌드가 중복 실행되지 않음 | 멱등키·타임아웃 후 상태 조회·에이전트 재시도 정책 |

## Top News 3 — AWS AgentCore Policy: 입력 차단과 출력 억제는 결과가 다르다

### 기능을 정확히 읽기

[AWS 공식 발표](https://aws.amazon.com/blogs/machine-learning/enforce-content-safety-with-guardrails-with-policy-in-amazon-bedrock-agentcore/)는 AgentCore Gateway 경계에 Policy in AgentCore와 Amazon Bedrock Guardrails를 결합하는 예시다. 정책 엔진은 target으로 향하는 입력에서 지정한 필드를 추출해 평가하고, 도구 실행 결과의 출력도 지정한 필드에 대해 평가할 수 있다. 공급사가 공개한 예시는 콘텐츠 필터, 프롬프트 보안 필터, 민감정보 탐지를 다룬다. 단순히 agent 프롬프트에 안전 문장을 넣는 방식과 달리 Gateway 밖에서 판단한다는 점이 핵심이다.

정책은 target schema를 알아야 한다. 예제에서 입력의 `context.input.prompt`, 출력의 `context.output.result`는 우연히 고른 JSON 경로가 아니라 대상 schema에서 읽을 수 있는 필드다. MCP tool은 tool schema가 있고, HTTP target은 OpenAPI 문서로 schema를 공급해야 한다고 AWS는 설명한다. schema가 틀리거나 새 버전에서 필드 이름이 바뀌면 필터가 읽는 데이터와 실제 데이터가 어긋날 수 있다. ‘가드레일을 켰다’보다 ‘어떤 입력·출력 필드를 검사하고 어떤 필드를 검사하지 않는가’가 더 중요한 운영 질문이다.

AWS의 예시는 모델이 없는 결정적 응답의 작은 HTTP agent와 Lambda-backed MCP tool을 사용해 정책 동작을 보여 준다. 그러므로 이 데모의 허용·거부 결과를 모든 실제 모델 프롬프트나 공격에 대한 탐지율로 해석하면 안 된다. content filter의 신뢰도 임계값 `0.2`도 예시 구성의 값이다. 업무 문맥의 오탐·미탐, 언어별 차이, 입력 길이, 출력 형식에 따라 실제 정책과 평가셋을 조정해야 한다.

### 입력 거부와 출력 억제를 구별해야 하는 이유

입력 거부는 요청이 target에 도달하기 전에 일어난다. 이 경우 백엔드 작업이 실행되지 않았다는 점이 비용·부작용 통제에 중요하다. 출력 억제는 target이 이미 실행돼 결과를 Gateway까지 돌려준 뒤 그 결과를 사용자·에이전트에게 전달하지 않는 조치다. 출력 억제는 민감정보 노출을 줄일 수 있지만, 도구가 이미 비용을 지불했거나 DB를 수정했거나 외부 메시지를 보냈다면 그 결과를 되돌릴 수 없다. 따라서 안전 대시보드에서 `input_denied`와 `output_suppressed`를 하나의 ‘차단 건수’로 합산해 피해 방지액이라고 보고하면 과장이다.

특히 쓰기 도구의 출력이 민감하다는 이유로 억제됐을 때 위험하다. 클라이언트는 오류를 받지만 백엔드는 성공했을 수 있다. 모델이나 사용자가 오류를 보고 같은 도구를 다시 호출하면 결제가 두 번 되거나 이슈가 중복 생성될 수 있다. ‘사용자에게 결과를 보여 주지 못했다’와 ‘행위가 수행되지 않았다’를 구별하는 상태 모델이 필요하다. 멱등키와 결과 조회 API가 없는 쓰기 도구라면 output suppression 뒤 자동 재시도는 피해야 한다.

MCP 오류의 외형도 중요하다. AWS 데모에서 MCP target의 입력 거부는 **HTTP 200** 안에 JSON-RPC `error.code: -32002`와 `tool execution denied` 메시지로 반환될 수 있다. 출력 억제도 JSON-RPC 오류로 나타난다. 반면 HTTP target의 입력 거부 및 두 target의 출력 억제는 HTTP 403 형태를 보인다. HTTP 상태 코드만 성공 판정에 쓰면 정책 거부를 성공으로 집계하고 재시도·UI 처리도 틀릴 수 있다. MCP 클라이언트는 JSON-RPC `error` 필드와 도구 결과의 `isError`를 해석하고, API gateway·APM·비용 지표는 별도 도메인 상태로 기록해야 한다.

### 로깅의 비대칭을 운영 모델에 반영한다

AWS 원문은 MCP target과 HTTP target의 로그가 다르다고 설명한다. MCP target에서는 prompt와 정책 판정을 볼 수 있다. HTTP target은 허용된 요청만 Gateway에 남고 요청 body는 기록하지 않으며, 거부된 요청은 Gateway 로그가 없을 수 있다. agent에 도달한 prompt는 runtime 로그에서 볼 수 있고, 예제의 점검 스크립트는 두 로그 그룹을 `trace_id`로 결합한다. 이 차이를 모르면 ‘거부 로그가 없으니 거부가 없었다’고 잘못 결론 내린다.

개인정보 관점에서는 본문 로깅을 무턱대고 늘리는 것도 해법이 아니다. 판정 ID, 정책 버전, 필드 경로, target, 요청 분류, timestamp, trace ID, 오류 코드만으로도 운영 추세를 볼 수 있는지 먼저 정한다. 특정 오탐을 조사할 때만 제한된 담당자가 원문 입력을 열도록 보관·권한·만료를 정한다. 민감정보가 포함된 output을 막는 정책의 감사 로그가 그 민감정보를 다시 평문으로 복제하지 않도록 해야 한다.

### 개발자에게 의미: 정책은 ‘모델 품질’이 아니라 실행 계약

사용자의 무해한 보안 교육 질문에 폭력 키워드가 들어갈 수도 있고, 악성 요청은 특정 키워드가 없어도 위험할 수 있다. 따라서 임계값 하나로 안전성을 선언하지 말고, 주요 업무 시나리오마다 허용·거부·검토의 기대 결과를 작성한다. 또한 tool의 schema 버전을 변경할 때 policy path가 여전히 유효한지 CI에서 검사한다. HTTP와 MCP 두 경로가 같은 정책 의도를 구현한다고 하더라도 응답 표현과 로그 표면이 다르므로 각각 시험해야 한다.

권한 정책과 콘텐츠 정책은 상호 보완적이다. 예를 들어 ‘이 사용자는 결제 환불 도구를 호출할 수 없다’는 권한 정책은 입력 문장이 무해해 보여도 강제돼야 한다. ‘환불 도구 호출 권한은 있지만 카드번호를 출력에 포함하면 안 된다’는 출력 정책은 권한 정책만으로 해결되지 않는다. 사용자 의도, API permission, 콘텐츠 분류, 데이터 민감도는 각각 다른 축이다. 한 축의 녹색 상태를 전체 안전성으로 오해하지 않는 운영 화면이 필요하다.

### 운영 포인트: 판정별 조치 표준화

| 판정 | 백엔드 실행 여부 | 사용자 표시 | 자동 재시도 | 감사에 남길 최소 정보 |
| --- | --- | --- | --- | --- |
| `allowed` | 실행 | 정상 결과 | 일시 오류만 제한 재시도 | 정책 버전, target, trace, 백엔드 결과 |
| `input_denied` | 실행 전 차단 | 정책상 수행 불가와 가능한 대안 | 동일 입력 자동 재시도 금지 | 적용 정책, 분류, 호출 주체, target |
| `output_suppressed` | **이미 실행됐을 수 있음** | 결과 비공개, 작업 상태 별도 확인 | 멱등·조회 증거 없이 금지 | 실행 여부, backend operation ID, 출력 정책 |
| `policy_error` | 불확실 | ‘실행 확인 중’ 등 중립 상태 | 서버 측 상태 조회 후 결정 | 정책 엔진 오류, 전달 여부, 조회 결과 |

이 표는 공급사가 그대로 제공하는 상태 계약이 아니라 원문 동작을 바탕으로 한 애플리케이션 설계 제안이다. 특히 `policy_error`의 실제 실패 개방·폐쇄 동작은 적용 제품 구성과 문서를 확인해야 하며, 여기서 임의로 보장하지 않는다.

## Top News 4 — AWS HyperPod Studio: 폼·YAML·관측을 한 작업 화면에

### 무엇이 바뀌었나

[AWS 공식 글](https://aws.amazon.com/blogs/machine-learning/introducing-training-model-deployment-and-observability-capabilities-for-sagemaker-hyperpod-eks-in-sagemaker-studio/)은 SageMaker HyperPod의 EKS 오케스트레이션 환경에서 SageMaker Studio 안에 훈련 작업 제출, 모델 배포, 메트릭·로그 진단, 작업 우선순위 조정을 모았다고 발표한다. PyTorch와 Ray 훈련 작업을 폼으로 제출할 수 있고, 모델 소스로 JumpStart, 등록된 모델, 배포 가능 모델, S3, FSx를 선택할 수 있다. 생성 폼에는 실시간 YAML preview가 있어 Kubernetes manifest를 직접 작성하지 않는 사용자도 실제 리소스 구성을 볼 수 있다.

작업 화면에는 training과 inference 목록, 상태, stop·clone·delete 또는 scale 같은 생명주기 동작이 있다. 상세 화면의 Pods·Metrics·Activity 탭은 pod 상태, HyperPod Observability add-on의 메트릭, Kubernetes condition·event, CloudWatch 로그를 한 맥락으로 모은다. 이전에는 Grafana와 CloudWatch를 오가야 했던 진단을 Studio에서 할 수 있다는 것이 AWS의 설명이다. 화면이 데이터를 모아 보여 주는 것과 원본 관측 데이터가 누락 없이 수집된다는 보장은 다르므로 add-on 설치와 수집 파이프라인 상태를 함께 확인해야 한다.

클러스터 공유 상황에서는 HyperPod task governance가 Kueue 기반의 우선순위 큐를 제공한다. Studio의 Queue 화면에서 대기 중인 훈련·추론 작업의 생성자와 priority class를 보고, 권한이 있으면 우선순위를 조정한다. 이는 ‘GPU가 부족할 때 무엇을 먼저 실행할 것인가’를 data scientist가 볼 수 있게 한다. 그러나 우선순위 변경은 다른 팀의 작업 지연을 초래할 수 있다. 한 사람이 UI에서 바꿀 수 있는지보다 누가 어떤 기준으로 바꾸고 기록하는지가 중요하다.

### 전제조건과 배포 경계

이 기능의 전제는 HyperPod **EKS** 클러스터다. AWS 원문은 HyperPod Training Operator, HyperPod Inference Operator, KubeRay Operator, HyperPod Ray Endpoint Operator, task governance add-on, HyperPod Observability add-on, CloudWatch Observability EKS add-on, 연결된 Studio 도메인·권한을 열거한다. 실제로 사용할 기능에 필요한 구성과 지원 리전은 현재 문서에서 확인해야 한다. ‘Studio에 버튼이 생겼다’는 이유로 operator·add-on이 설치되지 않은 클러스터에서 같은 흐름을 기대하면 안 된다.

훈련 폼의 namespace는 격리와 quota의 경계다. compute configuration은 instance type, GPU·CPU·memory, EFA 같은 설정을 검증된 preset으로 재사용할 수 있게 한다. 그러나 preset을 선택하면 모든 작업에 최적이라는 뜻은 아니다. 훈련의 병렬 방식, checkpoint 크기, 데이터 읽기량, 모델 메모리 요구, 네트워크 대역폭을 보고 조정해야 한다. 권한이 있는 data scientist가 preset을 직접 만들 수 있으므로, 조직이 승인한 preset과 실험용 preset을 구분하는 관리가 필요하다.

AWS 원문에는 Ownership 선택도 있다. `Public`은 같은 namespace의 다른 사람이 stop·edit·delete할 수 있고, `OwnerOnly`는 생성자와 클러스터 관리자로 제한한다. 이 선택은 편의 옵션이 아니라 작업의 변경 권한을 좌우한다. 공유 팀 namespace라면 Public이 유용할 수 있지만, 중요한 장기 훈련이나 배포에서 다른 사용자가 쉽게 중지할 수 있는 위험도 있다. owner가 퇴사하거나 계정이 비활성화될 때 누가 관리할지도 고려해야 한다.

모델 배포 폼에서는 JumpStart의 미리 검증된 구성을 선택하거나 사용자 지정 image·시작 명령을 지정할 수 있다. 전자는 시작 장벽을 낮추지만 모델 사용 조건과 비용, 지원 인스턴스, 데이터 경로까지 자동 검증한다는 뜻은 아니다. 후자는 유연하지만 이미지 취약점과 실행 환경의 재현성 책임이 커진다. 배포 대상의 model artifact hash, image digest, inference configuration, quota, endpoint가 함께 버전 관리돼야 재현 가능한 롤백이 가능하다.

### 개발자에게 의미: 폼을 ‘검토 가능한 선언’으로 사용하기

폼 기반 UI의 가장 큰 위험은 쉬운 클릭으로 고가의 GPU 작업이 시작되는 데 반해 실제 Kubernetes 리소스가 보이지 않는 것이다. 이번 발표에서 live YAML preview가 유용한 이유는 추상화를 완전히 감추지 않기 때문이다. 팀은 제출 전 YAML을 읽어 namespace, image, resource request/limit, storage mount, 환경변수, 작업 이름, retry 정책, ownership을 확인할 수 있다. 그렇다고 preview만 저장해 두면 실제 적용된 리소스와 다를 수 있으므로, 배포 뒤 API로 읽은 live manifest와 기록을 비교하는 편이 안전하다.

Studio에서 pod·metric·event·log를 한 화면에서 보는 것은 장애의 첫 5분을 줄일 수 있다. 예를 들어 `Pending`이면 모델 코드 디버깅 전에 quota·node capacity·taint·image pull을 보고, `CrashLoopBackOff`이면 시작 명령·환경변수·secret mount를 보며, GPU 사용률은 높은데 훈련 throughput이 낮으면 입력 파이프라인·통신 병목을 본다. 이 흐름은 일반적인 Kubernetes 운영 해석이며 해당 Studio가 모든 원인을 자동 분류한다는 공급사 기능 주장이 아니다.

추론 서비스는 훈련과 다른 SLO를 가진다. 훈련은 완료 시간·checkpoint 복구·최종 artifact가 중요하고, 추론은 가용성·p95 지연·오류율·품질 드리프트·비용이 중요하다. 같은 Studio 안에 있다고 같은 dashboard 기준으로 평가해서는 안 된다. Queue에서 우선순위를 조정할 때도 고객 트래픽을 처리하는 추론과 지연 가능한 실험 훈련을 다르게 취급해야 한다.

### 운영 포인트: 하루짜리 PoC의 필수 증거

1. 지원 리전과 HyperPod EKS 클러스터, 필요한 operator·add-on 상태를 기록한다.
2. Studio에 연결된 domain·사용자 권한·namespace·compute preset을 문서화한다.
3. 작고 종료 조건이 명확한 PyTorch 또는 Ray 작업을 제출하고 YAML preview와 live manifest를 보관한다.
4. pod·metric·event·log 화면에서 같은 작업 ID가 연결되는지 확인한다.
5. 의도적으로 자원 부족 또는 잘못된 image를 넣은 비운영 작업에서 실패 신호가 어디에 나타나는지 본다.
6. 추론 배포 시 model source, image, scale 설정을 기록하고 요청 실패·복구·삭제를 확인한다.
7. Queue 우선순위 변경 권한이 의도한 사람에게만 있는지 시험하고, 변경 이력이 남는지 확인한다.
8. 실험이 끝나면 작업뿐 아니라 테스트용 클러스터·add-on까지 비용이 중단되도록 정리한다. 실제 삭제 명령은 운영 리소스와 공유 여부를 검토한 뒤 실행한다.

## 네 발표를 한 운영 아키텍처로 읽는 법

다음 표는 특정 공급사 조합을 반드시 구매하라는 설계가 아니라, 서로 다른 플랫폼을 비교할 때 빠지기 쉬운 질문의 목록이다.

| 경계 | 오늘 발표가 보여 준 구현 예 | 자체 제품에서 필요한 명시적 계약 | 실패 신호 |
| --- | --- | --- | --- |
| 실행 위치 | Foundry 관리면 + 고객 AKS 컴퓨트 | 어디에 pod·데이터·로그·모델 호출이 있는가 | pod pending, node 부족, 네트워크 거부 |
| 호출자 인증 | AgentCore Gateway inbound JWT | 누가 세션을 시작했는가 | 401/403, 토큰 만료, issuer 불일치 |
| 도구 권한 | 3LO·2LO·IAM outbound | 어떤 tool이 어떤 principal·scope로 동작하는가 | OAuth 동의 대기, scope 거부, IAM 403 |
| 콘텐츠 정책 | Gateway Policy + Guardrails | 입력·출력 중 어디서 무엇을 차단하는가 | JSON-RPC error, HTTP 403, 정책 판정 로그 |
| 훈련·배포 | HyperPod Studio + EKS operators | 생성한 manifest와 실제 실행 리소스가 일치하는가 | CR 상태, Kubernetes event, controller 오류 |
| 관측 | Studio의 pods·metrics·activity | 데이터 신선도와 trace ID가 이어지는가 | 로그 공백, 메트릭 지연, ID 불일치 |
| 비용 | AKS·Foundry·모델·AWS 클러스터·도구 호출 | 작업·사용자·테넌트별 비용을 어떻게 분해하는가 | 청구 항목과 작업 집계 불일치 |

이 표의 핵심은 **한 경계가 다른 경계의 대체물이 될 수 없다는 점**이다. 자체 클러스터는 권한 통제가 아니다. 사용자의 OAuth 동의는 콘텐츠 안전성 보증이 아니다. 출력 억제는 백엔드 실행 취소가 아니다. Studio의 오류 로그는 자격증명 회수의 증거가 아니다. 기능을 ‘에이전트 보안’ 한 줄로 평가하면 이런 차이가 사라진다.

## 개발자에게 의미: 실제 제품에 적용하는 설계 결정

### 1. 세션·작업·도구 호출을 다른 식별자로 다룬다

사용자의 한 요청은 여러 에이전트 세션과 도구 호출, 모델 호출, 훈련 작업으로 확장될 수 있다. `user_request_id`, `agent_session_id`, `tool_call_id`, `backend_operation_id`, `deployment_revision`을 구분해야 실패 원인과 재시도 범위를 알 수 있다. 결제·배포·빌드처럼 부작용이 있는 작업은 백엔드 멱등키를 `tool_call_id`에만 의존하지 않고 사용자의 논리적 의도에 연결해야 한다. 새 세션에서 같은 작업을 재시도할 수도 있기 때문이다.

예를 들어 ‘PR을 만들고 테스트 빌드를 돌려 달라’는 요청은 GitHub 3LO, CI/CD 2LO, 빌드 상태 조회, 최종 응답으로 이어진다. GitHub PR 생성은 성공했는데 CI/CD 인증이 실패하면 전체 요청은 부분 성공이다. 사용자가 다시 버튼을 눌렀을 때 두 번째 PR을 만들지 않고 기존 PR을 찾아 빌드만 재시도해야 한다. Gateway가 토큰을 갱신해 준다고 이 비즈니스 수준 멱등성이 자동으로 생기지는 않는다.

### 2. 권한 주체를 UI와 감사에 함께 남긴다

사용자에게는 ‘본인 GitHub 계정으로 PR 생성’, ‘조직 서비스 계정으로 테스트 빌드’처럼 실제 주체를 보여 준다. 운영 로그에도 동일한 구분을 남긴다. 3LO는 사용자 권한을 대리하지만 세션 컨텍스트가 잘못 섞이면 다른 사용자의 결과를 참조할 수 있다. 2LO는 사용자별 scope가 없을 수 있으므로 app 수준에서 요청자와 승인 기록을 붙여야 한다. IAM은 역할 이름과 resource policy가 실제 접근 범위를 결정한다. ‘에이전트가 했다’는 설명만으로는 사고 조사나 비용 배분이 불가능하다.

### 3. 정책 판정 시점을 도메인 상태로 표현한다

프런트엔드에서 `실패` 한 단어만 보여 주면 입력 거부, 출력 억제, 백엔드 실패, 타임아웃을 구별하지 못한다. 입력 거부는 ‘작업을 수행하지 않음’, 출력 억제는 ‘작업 결과 표시 제한—실행 여부 확인 필요’, 백엔드 실패는 ‘수행 실패’, 타임아웃은 ‘수행 여부 미확인’처럼 상태가 달라야 한다. 무엇이 실제로 일어났는지 확실하지 않으면 긍정·부정 어느 쪽으로도 단정하지 않는다. 특히 부작용 있는 tool에서 자동 재시도 버튼은 실행 여부 조회 뒤 활성화해야 한다.

### 4. 실행 위치 요구를 네트워크와 데이터 흐름으로 검증한다

‘고객 클러스터에서 실행’ 요구는 종종 데이터 주권, 네트워크 분리, 감사, 성능 예측 가능성 중 하나에서 나온다. 우선 어느 요구인지 문장으로 쓰고, 그 다음 Foundry·AKS·모델 endpoint·스토리지·로그 서비스 간 흐름을 그린다. 특정 경로가 외부 네트워크를 타면 private endpoint 또는 egress policy를 고려한다. 완전 관리형보다 자체 AKS가 낫다고 일반화하지 않는다. 규제·네트워크 요구가 약한 팀에는 클러스터 운영 부담을 줄이는 완전 관리형이 합리적일 수 있다.

### 5. 추상화 화면에서 원본 증거로 내려갈 수 있어야 한다

Studio의 작업 상태가 `Failed`라면 Kubernetes event, pod 종료 사유, CloudWatch 로그, GPU·CPU 메트릭으로 내려갈 수 있어야 한다. Gateway가 `Denied`라면 어떤 principal·policy·target·action이 관련됐는지 볼 수 있어야 한다. Foundry 호출 실패라면 관리면 라우팅, pod 준비, 모델 호출 중 어디에서 실패했는지 식별해야 한다. ‘하나의 화면’은 원본을 없애는 UX가 아니라 원본으로 향하는 맥락을 제공하는 UX일 때 운영 가치가 있다.

## 운영 포인트: 출시 전 검토표

### 권한·인증

- 사용자 명의와 서비스 명의 행위를 분리하고 도구별 기본 권한을 문서화한다.
- OAuth scope가 백엔드 resource server에서 실제 action별로 검사되는지 부정 테스트를 수행한다.
- Gateway의 tool 정책과 백엔드 scope를 둘 다 확인한다. 어느 하나만 있으면 충분하다고 적지 않는다.
- 동의가 필요한 3LO 도구와 무인 실행되는 2LO·IAM 도구를 섞은 작업에서 대기·재개 상태를 정의한다.
- 토큰 회수 뒤 새 백엔드 호출뿐 아니라 이미 세션에 들어온 데이터의 보존·폐기도 별도로 다룬다.
- 인증 실패 로그에서 비밀값·원본 토큰이 출력되지 않는지 점검한다.

### 정책·데이터

- 모든 target의 schema 버전과 정책 field path를 릴리스에 묶는다.
- 입력 차단과 출력 억제를 다른 지표로 집계한다.
- 출력 억제 뒤 백엔드 부작용이 발생했을 수 있음을 UI·재시도 로직에 반영한다.
- HTTP 200만 보고 MCP 성공이라고 판정하지 않는다. JSON-RPC 오류와 `isError`를 검사한다.
- prompt·tool output을 감사할 때 최소 수집, 접근 권한, 보존 기간을 정한다.
- 안전 정책 오탐·미탐 검증에는 실제 언어·형식·업무 시나리오별 자료를 사용한다.

### 클러스터·배포

- 배포 image digest, 모델 artifact, YAML, namespace, compute preset, cluster 버전을 한 릴리스 기록에 묶는다.
- node pool 용량과 세션 동시성, GPU quota, autoscaling 시간을 부하 시험한다.
- Studio의 작업 소유권(`Public`/`OwnerOnly`)이 팀의 운영 권한과 맞는지 확인한다.
- 우선순위 변경은 다른 팀에 미치는 영향을 보이고 변경자를 기록한다.
- 모니터링 add-on·operator 설치 여부와 데이터 신선도를 작업 성공률과 별도로 본다.
- 미리보기 기능의 제한과 가격 변화를 정기적으로 확인한다.

### 장애 대응

- `정책 입력 거부`, `출력 억제`, `OAuth 동의 대기`, `백엔드 권한 거부`, `클러스터 자원 부족`, `모델 오류`를 다른 incident class로 둔다.
- 부작용이 있는 도구의 타임아웃은 operation ID 조회 후 재시도한다.
- IAM 정책 변경의 전파 시간, OAuth 회수의 다음 호출 적용, 세션 context의 잔존을 따로 검증한다.
- 담당자가 보는 첫 화면에 마지막 정상 처리 시각·마지막 원본 이벤트 시각·현재 릴리스 ID를 함께 표시한다.
- 롤백은 agent 코드만이 아니라 policy 버전·credential provider·target schema·image·model을 포함한다.

## 사례로 보는 네 경계의 충돌

### 사례 A — Foundry 자체 AKS에서 pod는 올라왔지만 응답이 늦다

pod가 `Running`이면 클러스터 배치에는 성공했을 수 있다. 그러나 모델 endpoint rate limit, private DNS 오류, GitHub 동의 대기, 외부 검색 지연은 계속 가능하다. 먼저 요청 trace를 pod 생성 대기·이미지 시작·모델 호출·도구 호출·응답 조립으로 나누고 각 단계의 p50·p95와 실패율을 본다. pod가 Running이라는 이유로 ‘Foundry 문제 없음’ 또는 ‘모델이 느림’을 단정하지 않는다. 세션별 pod 방식에서 cold start와 node scale-out의 차이도 분리한다.

### 사례 B — 3LO 동의 뒤 CI/CD 빌드가 승인 없이 실행된다

사용자의 GitHub OAuth 동의는 해당 GitHub 권한 위임이다. 같은 자연어 작업 안에서 2LO로 CI/CD 빌드가 실행되면 이는 machine client 권한이다. 빌드가 영향이 낮은 테스트 환경이면 자동 실행이 합리적일 수 있지만, 배포나 운영 데이터 변경으로 연결되면 별도 업무 승인 경계가 필요하다. Gateway가 두 도구를 같은 MCP endpoint에서 보여 준다는 이유로 두 권한을 같은 승인으로 취급해서는 안 된다.

### 사례 C — 개인정보가 포함된 도구 결과를 출력 정책이 막았다

사용자는 결과를 보지 못하지만 도구는 이미 고객 레코드를 조회했다. 조회 기록·비용·접근 감사는 남아야 한다. 도구가 쓰기 작업이었다면 수행 여부를 먼저 확인한다. 출력 억제를 ‘아무 일도 없었다’로 기록하면 뒤따른 자동 재시도가 중복 변경을 만들 수 있다. 원본 데이터는 가능한 한 tool output 단계에서 최소화하고, 필요 없는 필드가 에이전트에 도달하지 않도록 백엔드 권한과 query projection을 먼저 줄인다.

### 사례 D — MCP 호출이 HTTP 200인데 정책 거부됐다

API gateway 지표에서는 성공으로 보이지만 JSON-RPC 본문에는 `-32002` 오류가 있다. 클라이언트가 본문을 해석하지 않으면 에이전트가 빈 결과를 받은 것으로 오인하거나 같은 호출을 반복한다. 수집 파이프라인은 transport 성공과 business 성공을 별도로 기록해야 한다. 경보는 HTTP 상태가 아니라 `policy_decision`과 `jsonrpc.error.code`에 걸어야 한다.

### 사례 E — Studio에서는 GPU 작업 실패만 보이고 원인을 모른다

`Failed`라는 요약은 출발점이다. pod가 한 노드에서만 실패했다면 pod별 상태·이벤트를 보고, image pull 문제면 registry 권한·태그를, OOM이면 resource limit·모델 크기를, checkpoint 오류면 S3·FSx 경로와 권한을 본다. Studio가 이러한 신호를 모아 보여 주는 것이 발표의 가치지만, 운영자는 원인별 복구 정책을 스스로 정의해야 한다. 무작정 재제출하면 GPU 비용만 늘어난다.

### 사례 F — 팀 A의 우선순위 상향이 팀 B의 추론을 밀어낸다

Kueue 기반 task governance가 대기 작업 우선순위를 조절할 수 있게 한다. 공유 클러스터에서 우선순위 변경은 다른 작업의 시작 시간을 바꾸므로 단순 UI 편의가 아니라 자원 배분 결정이다. 고객 요청을 받는 추론, 긴급 재훈련, 배치 실험의 등급을 미리 합의하고, 상향 권한과 만료 시점을 둔다. 일시적 긴급 작업이 영구 최고 등급으로 남지 않도록 한다.

### 사례 G — 보안 사고 대응으로 OAuth 토큰을 회수했다

새 GitHub 호출은 실패하더라도 agent의 기존 응답 context에는 이미 읽은 내용이 남을 수 있다. 사고 대응은 토큰 회수·Gateway target 일시 중지·세션 종료·사용자에게 노출된 산출물 점검을 별개 단계로 둔다. IAM 역할이라면 정책 전파 시간도 고려한다. ‘접근 차단 완료’는 새 호출이 거부됨을 확인하는 증거가 있어야 하며, ‘데이터 유출 없음’과는 다른 결론이다.

### 사례 H — 자체 AKS를 쓰니 데이터가 모두 자사 네트워크에 있다고 가정한다

실행 pod가 고객 클러스터에 있다는 사실만으로 모델 호출, 관리 API, 컨테이너 이미지, 로그, 도구 결과의 경로를 설명할 수 없다. 요청별로 ingress·egress와 저장 지점을 확인하고, 실제 DNS·route·firewall 로그로 검증한다. 요구가 ‘모든 처리의 특정 리전 유지’인지 ‘실행 컴퓨트의 고객 운영’인지 구분해야 올바른 제품 선택을 할 수 있다.

## 실무 적용 순서: 2주 파일럿 제안

이 절은 공급사의 출시 계획이 아니라 팀이 오늘 발표를 평가할 때 쓸 수 있는 순서다. 실제 기간은 조직 규모와 승인 절차에 따라 달라진다.

**첫째 날: 요구의 문장화.** 자체 클러스터가 필요한 이유, 사용자 명의 도구와 기계 명의 도구, 금지할 입력·출력 유형, 훈련·추론의 SLO를 적는다. ‘보안 강화’ 같은 포괄 문장 대신 ‘사용자가 승인하지 않은 GitHub 저장소에는 PR 생성 불가’, ‘고객 주민번호는 도구 결과에서 에이전트로 전달 금지’처럼 검증 가능한 문장으로 바꾼다.

**둘째~셋째 날: 경계도와 비용표.** 관리면, 실행면, identity, 저장소, 모델 endpoint, 외부 도구, 로그 저장소 사이의 호출을 화살표로 그린다. 각 경로에 principal·데이터 종류·과금 주체·장애 소유자를 붙인다. 자체 AKS를 선택한다면 node pool 유휴 비용을 포함하고, 관리형 선택지는 클러스터 관리 인건비 절감까지 포함해 비교한다.

**넷째~여섯째 날: 최소 경로 구현.** 읽기 전용 도구 하나, 사용자 3LO 도구 하나, 기계 2LO 도구 하나를 선택한다. 처음부터 모든 도구를 붙이지 않는다. Foundry·AKS 후보는 단일 이미지를 digest로 배포하고 세션 호출을 기록한다. HyperPod 후보는 작은 훈련 작업과 하나의 추론 배포만 실험한다. 각 실험은 자체 공식 가이드의 지원 지역과 미리보기 제한을 확인한다.

**일곱째~아홉째 날: 부정 테스트.** 권한 없는 사용자, 만료 토큰, 회수 토큰, 잘못된 scope, 잘못된 schema path, 정책 입력 거부, 출력 억제, pod 자원 부족, 이미지 pull 실패를 시험한다. 성공 흐름보다 이 단계에서 실제 책임 경계가 드러난다. 상태가 불확실한 쓰기 작업은 재시도 전에 operation 조회가 되는지도 확인한다.

**열째~열둘째 날: 관측·비용 대조.** 사용자 요청 ID에서 backend operation ID까지 trace가 이어지는지, 도구 호출 수와 청구 자료가 대략 일치하는지, metric freshness가 표시되는지 확인한다. 모델 품질만으로 PoC를 합격시키지 않는다. 사용자 동의 UX, 정책 거부 UX, GPU 작업 실패 UX도 실제 담당자가 설명할 수 있어야 한다.

**마지막 날: 운영 결론.** 지원되지 않는 preview 기능, 미완성된 권한 경계, 예상 초과 비용, 장애 대응의 공백을 목록으로 남긴다. 채택 여부를 `사용 가능`, `조건부`, `보류` 중 하나로 내리고 조건부라면 필요한 기능·담당자·검증 증거를 명시한다. 시연이 잘 됐다는 이유로 프로덕션 권한을 즉시 부여하지 않는다.

## 심층 분석 1 — ‘어디서 실행하나’보다 먼저 정의할 책임 경계

자체 클러스터 호스팅의 의사결정은 클러스터 보유 여부만으로 끝나지 않는다. 고객이 실행 컴퓨트를 맡는다는 것은 capacity planning, node image 패치, 네트워크 경로, 이미지 공급망, 스토리지 가용성, 운영자 권한까지 책임을 갖는다는 뜻이다. 동시에 Foundry가 제공하는 API·오케스트레이션·관리 구성요소의 장애는 고객이 내부에서 모두 고칠 수 있는 영역이 아니다. 양쪽 책임을 ‘공유 책임’이라는 추상적 문구로 남겨 두면 장애 시 서로의 로그만 요청하다 시간이 흐른다. 실제로는 요청 흐름마다 소유자를 정해야 한다.

예를 들어 `azd deploy`가 성공했는데 첫 호출이 실패할 수 있다. 이때 이미지가 ACR에 올라간 사실은 배포가 완전히 성공했다는 증거가 아니다. Foundry에 등록된 배포 버전, AKS의 pod 생성 여부, 이미지 pull 권한, Workload Identity, 모델 접근 권한을 차례로 확인해야 한다. 반대로 pod가 떴고 모델 호출까지 성공했지만 최종 응답이 실패했다면 마지막 라우팅·세션 상태·클라이언트 취소를 본다. 각 지점의 성공·실패를 하나의 ‘배포 성공’으로 묶으면 운영자에게 필요한 정보를 잃는다.

관리형과 자체 AKS를 비교하는 기술 의사결정 기록에는 최소한 다음 질문이 포함돼야 한다. **실행 위치 요구는 법적 요구인가, 조직 표준인가, 단순 선호인가?** 어떤 데이터가 그 실행 환경에 들어오는가? 모델 API는 같은 네트워크·지역에 있는가? 도구 응답이 외부 SaaS로 나가는가? node image 패치 주기는 누가 책임지는가? 예상 동시 세션과 세션당 CPU·메모리 사용량은 얼마인가? 노드가 없어 새 세션이 대기할 때 사용자는 어떤 상태를 보는가? 비용은 유휴 클러스터가 지배하는가, 모델 호출이 지배하는가? 재난 복구를 위해 같은 설정을 다른 리전에 재현할 수 있는가? 이 질문에 답하지 못하면 ‘자체 AKS라서 안전하다’도 ‘관리형이라서 충분하다’도 검증되지 않은 선호다.

**격리의 단위**도 세분화해야 한다. AWS Gateway의 target은 인증·도구 호출의 단위이고, Microsoft의 세션 pod는 실행 환경의 단위이며, HyperPod namespace는 훈련·배포 리소스 할당의 단위다. 각 단위의 경계가 다르다. 세션 pod가 분리돼도 공용 node pool과 NAT를 공유할 수 있고, target이 분리돼도 같은 Gateway의 inbound identity를 공유할 수 있다. namespace가 달라도 같은 클러스터의 물리 GPU를 놓고 경쟁한다. 어느 단위를 보안 경계로, 어느 단위를 비용 경계로, 어느 단위를 장애 격리 경계로 보는지 명시해야 한다.

### 책임 분해 예시

| 사건 | 우선 확인할 증거 | 첫 담당 | 공급사 지원이 필요한 조건 |
| --- | --- | --- | --- |
| Foundry 호출이 인증 전 거부 | 사용자·앱 인증 실패 코드, 리소스 상태 | 애플리케이션 인증 담당 | 문서와 일치하는 토큰·권한인데 관리 API가 거부 |
| AKS에 pod가 생성되지 않음 | cluster event, node capacity, admission, Foundry 라우팅 trace | 플랫폼/AKS 담당 | 클러스터 조건이 충족되는데 관리 구성요소가 배포·라우팅 실패 |
| pod는 준비됐지만 모델 호출 불가 | Workload Identity, DNS, route, 모델 권한, egress | 네트워크·identity 담당 | 정상 자격·경로인데 서비스 endpoint 응답 이상 |
| AgentCore 3LO 승인 링크 없음 | MCP 버전, Gateway target 설정, 클라이언트 elicitation 지원 | 에이전트 통합 담당 | 지원 버전·클라이언트 조합에서 링크 미반환 |
| 2LO가 금지된 도구도 실행 | Gateway Cedar 정책과 백엔드 scope 검사 | 보안·백엔드 담당 | 문서의 정책이 적용됐는데 Gateway 판정이 다름 |
| 정책이 출력은 막았지만 DB가 바뀜 | backend operation ID와 정책 로그 | 백엔드·제품 담당 | 정책이 입력 단계에서 차단돼야 했는데 호출 전달 |
| HyperPod 작업 지연 | Kueue queue, quota, node/GPU, priority class | ML 플랫폼 담당 | 지원되는 클러스터에서 Studio 표시와 실제 상태 불일치 |

이 표의 ‘첫 담당’은 보편적인 조직도 아닌 예시다. 중요한 것은 담당자가 누구인지보다 **어떤 증거를 먼저 확보하면 경계를 좁힐 수 있는가**다. 공급사 지원 티켓에는 재현 가능한 시간·리전·리소스 ID·trace ID·정책 버전·설정의 비밀 제거본이 있어야 한다. ‘안 됩니다’라는 증상만 전달하면 내부 문제와 서비스 문제를 구별할 수 없다.

### 실행 클러스터의 변경 관리

자체 AKS의 장점은 클러스터 정책을 조직 기준에 맞출 수 있다는 점이다. 그러나 Kubernetes 업그레이드와 node image 교체가 Foundry 관리 구성요소, Kata VM isolation, OIDC issuer, CNI, network policy에 영향을 줄 수 있다. 한꺼번에 모든 노드를 교체하지 말고 작은 canary node pool에서 새 세션 생성·모델 호출·도구 호출을 확인한다. 세션 pod가 오래 살아 있으면 node drain이 작업을 중단할 수 있으므로 요청의 재개 가능성과 사용자에게 보이는 실패 메시지를 확인해야 한다. 운영 환경에서 세션의 최대 수명과 drain grace period를 별개로 정의한다.

이미지 배포도 두 시계가 있다. 애플리케이션 image digest가 바뀌는 시점과 Foundry 관리 구성요소가 갱신되는 시점이다. 장애가 후자와 일치한다면 애플리케이션 롤백만으로 해결되지 않을 수 있다. 릴리스 로그에는 앱 이미지, Foundry 리소스 구성, cluster version, node image, 네트워크 정책, 모델 endpoint 버전을 함께 기록한다. 같은 사용자 프롬프트가 다르게 동작할 때 모델 변경만 의심하는 편향을 줄일 수 있다.

## 심층 분석 2 — 다중 인증 Gateway의 최소 권한 설계

도구 카탈로그가 커지면 ‘각 도구가 필요로 하는 권한’과 ‘에이전트가 실제로 사용할 수 있는 권한’이 달라지기 쉽다. AgentCore Gateway는 target 등록과 인증 처리를 중앙화한다. 이 덕분에 새 백엔드를 agent 코드 변경 없이 붙일 수 있지만, 관리자가 부주의하게 강력한 target을 등록하면 agent가 발견 가능한 행동도 즉시 늘어난다. AWS 글은 target 등록 후 도구가 다음 연결에서 보일 수 있다고 설명한다. 따라서 target 추가는 UI 메뉴 추가가 아니라 **에이전트 능력 확장 릴리스**로 관리해야 한다.

세 축의 권한을 구별한다. 첫째, **inbound 권한**: 누가 Gateway 자체에 연결할 수 있는가. 둘째, **Gateway action 권한**: 연결한 caller 또는 에이전트가 어떤 MCP tool을 실행할 수 있는가. 셋째, **resource server 권한**: 백엔드 API가 전달받은 OAuth scope나 IAM principal을 어떤 세부 자원·행동에 허용하는가. 첫 축에서 로그인에 성공했다고 두 번째·세 번째 축이 통과돼야 하는 것은 아니다. 세 번째 축이 넓다고 두 번째가 자동으로 좁아지지도 않는다. 방어가 겹치는 것은 낭비가 아니라 다른 실패 모드를 막는다.

자연어 작업은 여러 권한을 묶기 때문에 승인 UX도 별도로 설계해야 한다. ‘이슈를 확인하고 테스트를 돌려 수정 PR을 열어 줘’라는 요청에는 이슈 조회, 리포지터리 읽기, 빌드 실행, PR 생성이 있다. 이슈·코드 읽기는 조회 권한이고, 빌드는 리소스·비용을 소비하며, PR 생성은 사용자 명의의 외부 쓰기다. 첫 3LO 동의는 GitHub 권한을 부여하는 절차이지만, 특정 PR의 내용에 대한 출판 승인과 같지 않다. 작업 계획 화면에는 단계별 권한 주체와 부작용이 보여야 한다. 승인 단계가 필요하다면 그 단계에서 구체적인 대상 리포지터리·브랜치·변경 요약을 표시한다.

### 도구별 권한 계약 예시

| 도구 | 권장 주체 | 최소 자원 범위 | 부작용 | 실패 후 확인 방법 |
| --- | --- | --- | --- | --- |
| `search_repositories` | 3LO 사용자 | 해당 사용자가 볼 수 있는 저장소 | 조회 로그 | 동일 조건 재조회 가능 |
| `create_pull_request` | 3LO 사용자 | 지정 저장소·브랜치 | 외부 기록 생성 | PR 번호·head SHA로 중복 확인 |
| `trigger_build` | 2LO 기계 | 승인된 프로젝트·환경 | 컴퓨트 비용·artifact 생성 | build ID·idempotency key 조회 |
| `get_build_status` | 2LO 기계 또는 제한된 조회 주체 | 자신이 시작한 빌드 또는 승인된 프로젝트 | 조회 | build ID 조회 결과 |
| `internal_whoami` | IAM Gateway 역할 | 특정 내부 MCP 서버 | 조회 | 호출 trace와 서버 로그 |
| `deploy_production` | 별도 제한 주체·승인 게이트 | 특정 서비스·환경 | 운영 변경 | 배포 ID·revision·롤백 상태 |

표의 도구는 AWS 글의 예시를 바탕으로 일부 일반화한 설계안이다. 특히 `deploy_production`은 원문 데모의 기능이라고 주장하지 않는다. 이 행을 넣은 이유는 빌드와 배포를 단일 machine client에 묶을 때 생길 권한 확장을 드러내기 위해서다.

### 회수 테스트를 ‘새 호출’과 ‘기존 지식’으로 나눈다

사고 대응 팀은 토큰을 회수하고 곧바로 ‘접근 종료’라고 보고하기 쉽다. 그러나 AWS 글의 실험은 새 `get_me` 호출이 거부되는 동시에 이전 응답이 context에 남을 수 있음을 보여 준다. 따라서 회수 검증은 최소 두 가지 질문을 포함한다. **새 백엔드 호출이 실패하는가?** 그리고 **기존 세션이 이미 본 정보를 더 이상 사용자에게 제공하지 않아야 하는가?** 첫 번째는 credential·Gateway·백엔드의 검증 문제다. 두 번째는 세션 삭제·컨텍스트 보존·후속 답변 정책의 문제다. 둘 중 하나만 검증하면 회수 범위를 과대평가한다.

2LO의 회수는 client secret 회전 또는 credential provider 변경으로 이어질 수 있다. 이미 발급된 access token의 만료·철회 가능성은 인증 서버 정책에 달려 있다. IAM 역할 정책 변경은 AWS 원문이 지적했듯 전파 지연을 가진다. 따라서 긴급 차단 시에는 백엔드의 거부 규칙, Gateway target 비활성화, 네트워크 차단 등 각 조직이 가진 실질적 수단을 확인하고 실행 순서를 문서화한다. ‘IAM 정책 수정’ 한 줄이 즉각적인 전 세계 차단을 보장한다는 가정은 위험하다.

### scope 테스트는 허용 사례보다 거부 사례가 중요하다

`trigger_build`가 되는지 확인하면 연결성은 알 수 있다. 최소 권한은 **되어서는 안 되는 행동이 안 되는지**로 증명한다. 같은 2LO 토큰으로 프로덕션 배포, 다른 팀 프로젝트 빌드, 빌드 로그의 비밀값 읽기, 타인의 빌드 취소를 시도했을 때 백엔드가 거부하는지 확인한다. Gateway Cedar 정책이 도구 수준에서 거부하더라도 direct backend endpoint로 같은 토큰을 사용해 우회 가능한지 시험할 수 있어야 한다. 이 시험은 권한 부여의 책임이 resource server에 있음을 확인하는 데 중요하다.

도구 schema가 변경되면 권한 정책의 action 이름도 영향을 받을 수 있다. target 이름과 tool 이름을 합친 식별자를 정책에서 사용한다면, 이름 변경은 새 권한을 열거나 기존 권한을 의도치 않게 막을 수 있다. 새 도구 등록을 자동 동기화할 때는 기본 거부로 시작하고, 소유자가 읽기·쓰기·비용·데이터 민감도·주체를 검토한 뒤 허용 목록에 넣는다. MCP discovery가 편리할수록 이 등록 심사가 더 중요하다.

## 심층 분석 3 — 정책 엔진의 결과를 사용자 경험에 연결하기

콘텐츠 정책을 Gateway에 붙이는 것은 중앙화된 강제력에 이점이 있지만, 정책의 판정이 제품 사용자의 경험으로 어떻게 번역되는지는 개발자가 결정한다. ‘Request denied’라는 원본 오류를 그대로 보여 주면 사용자는 무엇을 수정해야 하는지 모른다. 반대로 ‘안전하지 않은 사용자’라고 단정하면 오탐에 의한 부당한 평가가 된다. 정책 UI는 **행위가 수행됐는지, 응답이 표시 가능한지, 사용자가 취할 수 있는 다음 단계가 무엇인지**를 알려야 한다.

입력 단계에서 금지된 요청은 실행되지 않았다는 사실을 명확히 전할 수 있다. 사용자가 수정 가능한 입력이라면 예시를 제공하되, 정책 우회 방법을 자세히 안내하지 않는다. 출력 단계에서 민감정보 때문에 결과가 억제됐다면 ‘도구가 실행됐을 수 있으므로 상태를 확인 중’이라고 표시한다. 쓰기 작업이면 backend operation ID를 조회해 성공·실패를 확정하고, 성공했다면 민감정보를 제거한 결과 또는 안전한 상태 요약을 제공할 수 있다. 단순 재시도를 사용자에게 권하지 않는다.

정책 판단에는 지연도 있다. 입력 검사와 출력 검사가 추가되면 응답 시간과 비용에 영향을 줄 수 있다. 공식 글은 모든 실제 워크로드에서 일정한 지연·비용을 보장하지 않으므로, 부하 시험에서 정책 활성화 전후의 p50·p95·p99와 비용을 비교한다. 긴 tool output을 검사할 때 어떤 필드와 길이를 검사하는지 정의하고, 미검사 영역이 있으면 보안 문서에 명시한다. 정책이 timeout되거나 backend Guardrails가 불가용한 경우의 실제 동작은 제품 구성 문서와 실험으로 확인해야 한다. 이 글에서 임의로 fail-open 또는 fail-closed를 선언하지 않는다.

### 상태 기계의 한 예

1. `received`: 에이전트가 tool 호출 의도를 만들고 애플리케이션이 대상·인자·요청자를 기록한다.
2. `input_policy_evaluating`: Gateway에서 입력 필드를 정책으로 평가한다.
3. `input_denied`: 백엔드에 전달되지 않았으며 사용자는 수정·대체 경로를 받는다.
4. `backend_running`: 정책을 통과했고 실제 tool이 실행 중이다.
5. `backend_committed`: 백엔드가 부작용을 확정하고 operation ID를 반환했다.
6. `output_policy_evaluating`: 결과 필드를 정책으로 평가한다.
7. `output_suppressed`: 결과는 숨기지만 작업 상태는 별도 표시하고 operation ID를 보존한다.
8. `completed`: 허용된 결과를 사용자에게 보낸다.
9. `unknown`: 연결 손실·타임아웃으로 실행 여부가 불명확하며 조회로 확정한다.

이 상태 기계는 AWS가 제공하는 API 명세가 아니라 제품 설계 예시다. 다만 AWS 원문의 입력 차단과 출력 억제 차이를 정확히 반영한다. 백엔드가 ‘응답을 보냈지만 아직 트랜잭션을 commit하지 않았다’ 같은 비동기 모델이면 `backend_committed`를 별도 완료 webhook·조회 결과로 옮겨야 한다. 핵심은 사용자가 보는 오류와 외부 시스템의 실제 상태를 혼동하지 않는 것이다.

### 오류 코드만으로 분석하지 않는다

AWS 데모의 HTTP target과 MCP target은 정책 거부를 서로 다른 전송 형태로 표현한다. MCP의 HTTP 200 + JSON-RPC `-32002`는 transport 성공이 business 실패인 사례다. 반대로 네트워크 단절의 HTTP 오류는 정책 거부가 아니다. 로그 파이프라인은 `transport_status`, `rpc_status`, `policy_decision`, `backend_status`, `user_visible_status`를 별도 필드로 둬야 한다. 이 중 하나가 없으면 ‘정책 거부율이 갑자기 0’이라는 현상이 실제 개선인지 parser 장애인지 알 수 없다.

오탐률 측정에는 분모가 중요하다. 정책이 평가한 전체 요청 수, 실제로 거부한 요청 수, 사람이 검토한 표본 수, 검토 뒤 오탐으로 판정한 수를 구별해야 한다. 사용자가 다시 표현해 통과한 요청까지 포함할지, 도구별로 비교할지, 언어별로 비교할지도 정의한다. ‘거부 건수 감소’는 실제 안전 개선이 아니라 사용량 감소, 정책 비활성화, schema 경로 오류일 수 있다. 모델·schema·정책 버전이 바뀐 날은 추세 그래프에 표시한다.

### 정책 변경을 릴리스로 다룬다

새 정책을 곧바로 차단 모드로 넣기 전에 가능하면 평가용 트래픽이나 로그 전용 정책으로 오탐을 관찰한다. AWS Gateway 글도 Cedar의 log-only 모드를 언급한다. 다만 콘텐츠 Guardrails의 특정 모드나 전환 절차가 동일하다고 가정하지는 말고 현재 문서를 확인한다. 배포 전에는 주요 정상 업무 문장, 명백히 금지할 문장, 경계 사례, 다국어 입력, 긴 첨부, 구조화된 tool output으로 테스트셋을 만든다. 릴리스 후에는 거부율뿐 아니라 업무 완료율·재시도율·사람 검토 요청도 본다. 안전성이 올라가도 제품이 사실상 작동하지 않으면 운영적으로 실패다.

## 심층 분석 4 — 훈련과 추론을 같은 클러스터에서 운영할 때

HyperPod Studio의 한 화면은 훈련·추론을 한 클러스터 자원 모델로 보게 만든다. 그러나 두 워크로드의 시간 구조가 다르다. 훈련은 수십 분~며칠 걸릴 수 있고, 중간에 checkpoint를 남길 수 있으며, 완료 뒤 artifact가 목적이다. 추론은 계속 떠 있는 endpoint의 응답성·가용성이 목적이다. 같은 GPU quota가 있어도 훈련 작업 하나의 지연과 추론 endpoint의 지연은 사용자 영향이 다르다. Queue의 priority class와 quota는 이 차이를 반영해야 한다.

작업이 `Pending`일 때는 세 가지 가능성을 먼저 분리한다. 요청 자원이 물리적으로 없는가, quota가 남지 않았는가, 더 높은 우선순위 작업이 먼저 실행되는가. HyperPod Studio의 Queue 화면은 대기 작업과 우선순위를 보이지만, ‘왜 언제 시작되는가’의 완전한 예측을 보장한다는 뜻은 아니다. 인스턴스 수급, node startup, 다른 작업 종료 시점이 영향을 준다. 사용자에게는 단일 ETA보다 대기 원인과 마지막 변경 시각을 보여 주는 편이 정직하다.

데이터 준비와 checkpoint 저장은 자주 훈련 병목이 된다. 작업 폼의 storage mount가 올바른지, S3·FSx의 읽기 권한과 처리량, dataset 버전, checkpoint 복구 경로를 검토한다. GPU 사용률이 낮다고 모델 코드가 비효율적이라고 바로 결론 내리지 않는다. 입력 파이프라인이 느리거나 네트워크가 막혔을 수 있다. 메트릭·Kubernetes event·CloudWatch 로그를 같은 작업 ID로 묶어 봐야 원인을 좁힐 수 있다.

### 훈련 작업의 완료 기준

훈련이 성공 상태로 끝났더라도 모델 artifact가 기대 경로에 있고, 학습 지표와 검증 지표가 저장됐으며, 재현 가능한 dataset·image·hyperparameter가 기록돼야 실무 완료다. UI의 녹색 상태는 컨테이너 프로세스의 종료를 뜻할 수 있지만 품질 기준 충족을 뜻하지 않는다. 반대로 작업이 실패했어도 유효한 checkpoint가 남았다면 전량 재시작 대신 복구할 수 있다. checkpoint가 부분적으로 기록되거나 이전 실험 artifact와 덮어쓰기된 경우는 더 위험하므로 artifact 경로에 run ID와 checksum을 둔다.

### 추론 배포의 완료 기준

배포 폼에서 모델을 선택하고 서비스가 Ready가 됐다고 최종 완료가 아니다. 실제 샘플 요청의 성공, p95 지연, 제한된 동시 부하, 고의로 잘못된 입력을 넣었을 때의 오류 처리, 모델 버전의 응답 메타데이터, 롤백 경로를 확인한다. JumpStart 모델은 시작하기 쉬운 출발점이지만 조직의 데이터 보존·라이선스·정확도 조건을 대신 결정해 주지 않는다. 커스텀 이미지라면 시작 명령과 종속 라이브러리의 버전도 artifact와 함께 묶는다.

### compute preset의 거버넌스

AWS는 검증된 compute configuration을 Studio에서 재사용할 수 있다고 설명한다. 여기서 ‘검증’은 입력 값·클러스터 설정의 유효성을 돕는 것이지 비용 최적화나 모델 품질 보증이 아니다. 조직이 preset을 제공할 때는 작은 실험용, 정규 훈련용, 긴급 추론 복구용 등 용도를 명확히 하고 예상 시간당 비용, 최대 GPU 수, 적용 namespace를 표시한다. 누구나 고비용 preset을 만들 수 있다면 quota와 승인 절차가 무력해질 수 있다. 반대로 preset을 지나치게 제한하면 data scientist가 비공식 우회 배포를 시작할 수 있어, 예외 신청 경로도 필요하다.

### 한 화면의 관측과 원본의 관계

Studio가 Kubernetes event·pod metric·CloudWatch log를 함께 보여 주면 초동 대응이 빨라진다. 하지만 시각화 화면이 잠시 비어 있을 때 원본 로그가 없는 것인지, add-on 수집이 지연된 것인지, 사용자 권한이 없는 것인지, UI 조회가 실패한 것인지 구별해야 한다. `last_event_at`, `last_ingested_at`, `last_rendered_at`을 나눠 생각하면 ‘0건’과 ‘미관측’을 분리할 수 있다. 대시보드는 원본의 대체물이 아니라 원본으로 가는 색인이라는 원칙은 오늘의 AgentCore 로그와도 통한다.

## 심층 분석 5 — 비용을 ‘모델 토큰’만으로 계산하지 않기

오늘의 네 발표를 비용 관점에서 보면 서로 다른 청구 단위가 있다. 자체 AKS의 node pool·스토리지·네트워크, Foundry hosted agent의 향후 별도 요금, 모델 API 토큰, AgentCore Gateway·Identity·Guardrails의 사용량, 외부 도구 API·CI/CD 컴퓨트, HyperPod GPU·데이터 저장·로그 수집이 각기 다르다. 정확한 가격은 리전·계약·미리보기 상태에 따라 달라지므로 이 글에서 특정 금액을 단정하지 않는다. 대신 비용을 어떤 단위에 배분할지부터 정해야 한다.

한 사용자 요청이 CI/CD 빌드를 실행하면 모델 호출 비용보다 빌드 비용이 클 수 있다. Guardrails가 output을 억제했어도 이미 실행한 backend 비용은 사라지지 않는다. 자체 AKS의 유휴 node는 요청이 없어도 비용을 만든다. HyperPod에서 잘못된 이미지 때문에 반복 실패하는 작업은 모델 품질 문제가 아니라 배포·운영 비용이다. ‘AI 기능 하나의 비용’을 토큰 요금표 하나로 설명하면 사업 판단이 틀어진다.

비용 할당의 기본 단위로 `tenant_id`, `project_id`, `user_request_id`, `agent_session_id`, `tool_call_id`, `backend_operation_id`, `cluster_workload_id`를 연결할 수 있다. 개인별 세밀한 비용 보고는 프라이버시와 내부 평가 문제를 낳으므로 기본 운영 화면은 팀·서비스 단위로 집계하고, 필요한 조사 권한만 별도로 부여한다. 비용 지표는 성공한 작업에만 매기면 안 된다. 정책 차단 전까지 발생한 모델 토큰, 실패한 클러스터 작업의 GPU 시간, 중복 재시도의 도구 비용도 실제 비용이다.

### 비용 식의 예시와 해석

`요청 총비용 ≈ 모델 호출비 + 실행 인프라의 배분비 + 정책 평가비 + 외부 도구비 + 저장·로그·네트워크비`처럼 항목을 나누면 편리하다. 이는 청구서 공식이 아니라 관리회계 모델이다. 공유 node의 배분비는 실제 사용 CPU·GPU 시간이나 예약량 중 어떤 것을 기준으로 하느냐에 따라 달라진다. 저활용 시간의 유휴비를 특정 요청에 모두 얹으면 실제 단가가 요동칠 수 있다. 따라서 `직접 변동비`와 `공유 고정비`를 구분해 보고한다.

정책 비용을 줄이려면 위험도에 따라 검사 대상을 다르게 할 수 있지만, 검사를 생략한 경로의 범위를 명확히 해야 한다. 큰 문서 검색 결과는 모든 원문을 model context에 넣기보다 필요한 부분만 추출할 수 있다. 장시간 에이전트 세션은 토큰·도구 호출·총 경과 시간에 각각 상한을 둘 수 있다. 그러나 비용 최적화가 정책을 우회하거나 감사 로그를 없애는 방식이면 장기적인 사고비용이 커진다. 효율과 통제를 같은 운영 지표에서 함께 봐야 한다.

### 비용과 품질의 동시 실험

PoC에서 두 구성을 비교할 때 같은 사용자 과제, 같은 데이터, 같은 성공 기준을 사용한다. 지표는 최종 작업 완료율, 사람이 수정한 시간, p95 응답시간, 정책 거부·오탐, 직접비, 공유 인프라비다. 더 빠른 모델이 비싸더라도 사람의 재작업이 크게 줄면 유리할 수 있다. 반대로 토큰비가 작아도 클러스터 유휴비가 크거나 사람이 운영에 매주 많은 시간을 쓰면 불리할 수 있다. 발표의 ‘사용하기 쉬움’을 운영의 전체 원가와 연결해 검증해야 한다.

## 심층 분석 6 — 감사 가능한 에이전트 이벤트 설계

감사 이벤트는 원본 프롬프트를 모두 보관하는 것과 다르다. 필요한 것은 ‘누가, 언제, 어느 권한으로, 무엇을 시도했고, 어떤 정책과 백엔드 결과가 있었는가’를 증거로 연결하는 것이다. 민감한 프롬프트와 도구 결과의 전체 본문을 무제한 저장하면 감사 시스템 자체가 새로운 정보 노출면이 된다. 우선 구조화된 메타데이터를 남기고 원문 보관은 별도 권한·기간·목적을 둔다.

한 도구 호출의 이벤트 스키마에는 `timestamp_utc`, `request_id`, `session_id`, `caller_principal`, `target`, `tool_action`, `outbound_principal_type`, `policy_version`, `policy_phase`, `policy_decision`, `transport_status`, `rpc_error_code`, `backend_operation_id`, `backend_status`, `data_classification`, `release_id`를 둘 수 있다. 각각의 값은 실제 수집 가능성과 개인정보 법적 근거를 확인해야 한다. 예를 들어 어떤 공급사 로그는 HTTP target의 요청 본문을 기록하지 않으므로, 모든 필드가 제품 기본 로그에서 자동으로 채워진다고 가정하지 않는다.

### 예시 이벤트의 뜻

`policy_phase=input, policy_decision=deny, backend_operation_id=null`이면 백엔드 실행 전 차단으로 해석할 수 있다. `policy_phase=output, policy_decision=suppress, backend_operation_id=abc`면 백엔드 수행 후 결과가 숨겨졌다는 뜻이다. `transport_status=200, rpc_error_code=-32002`는 MCP 정책 거부를 성공으로 집계해서는 안 되는 사례다. `outbound_principal_type=machine`과 `caller_principal=user42`가 함께 있으면 사용자 42가 시작한 작업이 기계 계정으로 백엔드를 호출했음을 뜻한다. 두 주체를 하나의 `user` 필드에 덮어쓰면 감사의 핵심이 사라진다.

이벤트를 연결할 때 시계 차이도 고려한다. Gateway, Kubernetes, 모델 서비스, SaaS API의 로그는 수 초 이상 차이 날 수 있고 각자 UTC·지역 시간 표기가 다를 수 있다. 동일한 ID가 있다면 시간 근접만으로 결합하지 말고 ID로 연결한다. ID가 없으면 조합 추정의 불확실성을 표시한다. ‘같은 초에 발생했으니 동일 작업’이라고 확정하면 동시 세션이 많은 서비스에서 잘못된 사고 결론에 이를 수 있다.

### 감사 저장소의 권한

개발자가 기능 디버깅을 위해 모든 사용자 프롬프트를 볼 수 있을 필요는 없다. 운영자에게는 오류 코드·정책 ID·trace와 비식별 메타데이터가 먼저 보이면 된다. 구체적인 민감정보 본문 접근은 보안·개인정보 담당자가 사건 번호와 기간을 지정해 열람하도록 할 수 있다. 열람 행위 자체도 감사 대상이다. 로그 삭제·보존 요구가 있는 조직이라면 원본, 파생 인덱스, 분석 대시보드, 백업에서 어떤 데이터가 남는지 구분해 문서화한다.

## 심층 분석 7 — 릴리스 게이트와 회귀 테스트의 우선순위

에이전트 플랫폼의 회귀는 모델 응답 문장만 달라지는 형태가 아니다. 새로운 target을 등록하면 도구 카탈로그와 권한 범위가 변하고, 정책 path를 바꾸면 검사되는 필드가 달라지며, AKS 업그레이드는 세션 pod 생성과 네트워크를 바꿀 수 있다. HyperPod operator를 올리면 CRD·상태 보고 방식에 영향을 줄 수 있다. 따라서 릴리스 게이트는 코드 단위 테스트를 넘어서 **계약 테스트**를 포함해야 한다.

### Gateway 계약 테스트

1. 최신 MCP 버전의 클라이언트가 `tools/list`에서 예상 target만 발견하는지 확인한다.
2. 신규 target 등록 전후의 도구 목록 diff를 리뷰한다.
3. inbound JWT의 issuer·audience·expiry가 잘못됐을 때 거부되는지 확인한다.
4. 3LO 승인 링크가 실제 사용자 클라이언트에 표시되고 승인 이후 같은 세션이 재개되는지 확인한다.
5. 2LO로 허용된 action이 성공하고 금지된 action이 Gateway와 백엔드에서 각각 거부되는지 확인한다.
6. IAM target의 역할·resource policy가 둘 다 맞을 때만 호출되는지 확인한다.
7. 토큰 회수 후 새 호출이 거부되고 기존 context 처리 정책이 실행되는지 확인한다.

### Policy 계약 테스트

1. policy field path가 현재 tool·HTTP OpenAPI schema의 실제 필드를 가리키는지 확인한다.
2. 무해한 정상 입력과 의도적으로 금지할 입력을 같은 target에서 비교한다.
3. 입력 거부 시 백엔드 operation이 생성되지 않았음을 확인한다.
4. 출력 억제 시 백엔드 operation이 이미 생성됐을 수 있음을 검출한다.
5. MCP의 HTTP 200 속 JSON-RPC 오류가 제품 상태 `blocked`로 바뀌는지 확인한다.
6. 정책 엔진 오류·타임아웃의 실제 처리 방식을 실험하고 문서와 대조한다.
7. 정책 버전 변경 후 거부율·완료율·재시도율의 이상을 관찰한다.

### 클러스터 계약 테스트

1. 배포 image digest와 실제 pod image digest가 일치하는지 확인한다.
2. 허용 namespace와 금지 namespace의 작업 생성 결과가 다르게 나타나는지 확인한다.
3. node가 부족할 때 새 세션·훈련 작업의 대기 상태가 사용자에게 설명되는지 확인한다.
4. Kubernetes event, workload metric, CloudWatch 로그가 동일 작업 ID로 연결되는지 확인한다.
5. node upgrade·drain 뒤 신규 세션이 생성되고 기존 세션 정책이 기대대로 동작하는지 확인한다.
6. 모델 배포 실패 뒤 이전 revision으로 돌아가고 실제 응답이 이전 revision인지 확인한다.
7. 테스트 리소스 정리 뒤 GPU·스토리지·네트워크 비용이 멈추는지 확인한다.

모든 릴리스에 위 항목을 전부 다시 실행할 필요는 없다. 변경이 닿는 경계에 따라 필수 시험을 선택한다. 다만 target 권한 변경처럼 사고 범위가 큰 릴리스는 허용 테스트보다 거부 테스트를 우선한다. 정책 경로 변경처럼 조용히 보호가 사라질 수 있는 릴리스는 ‘정상 요청이 되느냐’만으로 승인하지 않는다. 최소한 한 개의 명백히 막아야 할 예제가 실제로 막히는지 확인한다.

## 심층 분석 8 — 비교를 위한 의사결정 기록(ADR) 템플릿

제품팀이 오늘 발표를 평가하며 문서 한 장을 남긴다면 다음 항목이 있으면 좋다. 첫째, **결정할 질문**: 예컨대 ‘에이전트 실행 컴퓨트를 고객 AKS에 둘 것인가’처럼 하나의 선택으로 좁힌다. 둘째, **제약**: 특정 리전, 네트워크 격리, 조직의 Kubernetes 운영 능력, 예산 상한, 법적 데이터 보존 조건을 기록한다. 셋째, **대안**: 완전 관리형 Foundry, 자체 AKS Foundry, 자체 호스팅 에이전트 등을 같은 잣대로 비교한다. 넷째, **증거**: 공식 문서, 작은 PoC의 지연·오류·비용, 보안 리뷰를 링크한다. 다섯째, **미해결 사항**: preview 가격·기능 제한, 지원 리전, 장애 소유자를 적는다.

AgentCore Gateway라면 결정 질문은 ‘토큰 관리를 Gateway에 위임할 것인가’가 아니라 ‘각 backend action을 어느 주체와 정책으로 허용할 것인가’가 되어야 한다. Gateway 도입 자체는 관리 편의의 결정이고, 최소 권한의 구현은 별도 결정이다. Policy라면 ‘민감정보가 tool output에 포함됐을 때 차단’이라는 요구가 ‘백엔드에서 읽지 않기’인지 ‘에이전트에 전달하지 않기’인지 구분해야 한다. 두 설계는 효과와 비용이 다르다. HyperPod Studio라면 ‘UI로 쉽게 제출’과 ‘작업 승인·비용 통제’를 별도로 평가한다.

의사결정 기록의 결론은 흑백일 필요가 없다. `채택하되 3LO만 첫 단계에 적용`, `자체 AKS는 네트워크 검증 전까지 PoC`, `Guardrails는 읽기 도구부터 적용`, `HyperPod의 priority 변경은 관리자만 허용`처럼 범위를 줄일 수 있다. 기능의 제목을 그대로 채택 여부로 삼기보다 조직의 실패 허용 범위와 운영 역량에 맞는 단계로 쪼갠다. 공개 미리보기는 특히 되돌릴 경로와 가격 변화 감시 책임자를 명시해야 한다.

## 추가 실전 시나리오 — 발표를 설계로 번역하는 질문

### 1. 사용자가 ‘내 계정으로 PR을 만들어 달라’고 했는데, 빌드는 누구 계정인가

PR 생성은 GitHub 3LO의 사용자 권한으로 설명할 수 있다. 그러나 같은 요청에서 실행한 CI/CD 빌드는 AWS 예시처럼 2LO의 machine client로 실행될 수 있다. 사용자에게는 하나의 자연어 요청이지만 감사에는 두 principal이 존재한다. 빌드 서버가 단순히 machine client만 보고 시작자를 기록하지 않으면 나중에 어떤 사용자의 요청이 빌드를 만들었는지 추적하기 어렵다. 애플리케이션은 요청자와 승인된 작업 ID를 빌드 요청의 감사 메타데이터로 전달하고, 빌드 서버는 이 메타데이터를 신뢰 가능한 Gateway·서명된 호출과 연결해야 한다. 임의 문자열을 사용자가 넣을 수 있다면 attribution을 위조할 수 있으므로 별도 검증이 필요하다.

### 2. 사용자가 OAuth 동의를 철회한 뒤 에이전트가 이미 읽은 파일을 요약한다

새 도구 호출이 실패하더라도 기존 세션의 문맥은 남아 있을 수 있다. AWS 원문이 토큰 회수와 context-window의 차이를 공개한 이유다. 제품 정책이 ‘동의 철회는 앞으로의 접근만 금지’라면 기존 문맥을 어느 기간 유지할지 명확히 해야 한다. 정책이 ‘현재 세션의 사용도 중단’이라면 회수 이벤트를 세션 서버에 전파해 세션을 종료하고 후속 답변을 막아야 한다. 기술적으로 credential store가 토큰을 지우는 것과 model context가 삭제되는 것은 다른 시스템의 작업이다. 고객에게는 무엇이 즉시 중단됐고 무엇이 아직 처리 중인지 정확히 설명해야 한다.

### 3. 정책이 출력에서 개인정보를 감췄지만 검색 인덱스에는 남았다

Gateway의 출력 억제는 그 응답을 에이전트에 전달하지 않는 통제다. 백엔드의 검색 인덱스나 로그에 원본이 남아 있다면 데이터 최소화 요구를 완전히 충족하지 못한다. 원본 데이터가 tool에 들어가기 전 저장·조회 권한을 줄이고, 검색 결과가 필요한 필드만 반환하게 해야 한다. 도구가 광범위한 고객 레코드를 반환한 뒤 Gateway가 결과를 차단하는 구성은 마지막 방어선으로는 유용하지만, 최소 권한 데이터 접근의 대체물은 아니다. 자료의 저장 위치·보존 기간·삭제 방법까지 포함해 데이터 흐름을 그린다.

### 4. 정책이 정상 의료 문서의 폭력 관련 문장을 거부한다

콘텐츠 필터가 위험 단어를 포함한 문장을 평가할 때 실제 문맥은 의료 기록, 법률 문서, 소설, 보안 교육일 수 있다. 정상 문장을 거부했다면 단순히 임계값을 완전히 해제하기보다 해당 업무용 target·필드·사용자 역할을 분리하고 실제 오탐 사례로 테스트한다. 정책 판정의 목적은 위험 행동을 줄이는 것이지 특정 단어를 제품에서 없애는 것이 아니다. 정책 버전별 오탐의 영향을 업무 완료율과 함께 측정해야 한다. 반대로 오탐을 줄인다는 이유로 모든 위험 요청을 통과시키는 설정도 지양한다.

### 5. Foundry 자체 AKS에서 갑자기 동시 세션이 두 배가 됐다

원문은 동시성이 node pool 용량에 따른다고 설명한다. 새 세션 수가 늘어도 node가 즉시 준비되지 않으면 pod pending과 cold start가 증가한다. 사용자는 모델이 느려졌다고 느낄 수 있지만 실제 병목은 image pull 또는 스케줄링일 수 있다. 부하 시험은 동시성 상승 시각, node autoscaling 시작·완료, pod schedule, container ready, 첫 토큰 응답을 따로 기록한다. 오토스케일이 늦다면 최소 node 수를 늘리는 대신 유휴비를 감수할지, 대기열과 사용자 안내를 개선할지 결정해야 한다. 전체 응답 시간이 늘어났다는 그래프 하나로는 판단할 수 없다.

### 6. AKS node image 업데이트 뒤 일부 세션만 실패한다

서로 다른 node image를 가진 node pool에서 새 pod가 섞여 실행된다면 장애가 특정 node에 국한될 수 있다. 실패한 세션의 node, image digest, Kata isolation 상태, 네트워크 정책, DNS 결과를 비교한다. 동일 agent 코드가 일부 node에서만 실패한다면 모델 프롬프트 변경보다 클러스터 변경이 우선 가설이다. canary node pool에 작은 트래픽을 먼저 보내는 이유가 여기 있다. 롤백은 agent 이미지가 아니라 node image 또는 CNI 설정이어야 할 수도 있다. 운영 기록에 클러스터 버전·node image가 누락되면 이 비교가 불가능하다.

### 7. Gateway에 새 target을 등록했더니 에이전트가 예상치 못한 도구를 사용한다

하나의 MCP endpoint에서 자동 discovery가 일어나면 새 target은 agent에게 새 행동 선택지를 제공한다. target 등록을 권한 심사 없는 연결 설정으로 취급하면 도구 카탈로그가 조용히 확장된다. 릴리스 전에 `tools/list`의 이전·이후 diff를 확인하고, 새 tool의 읽기·쓰기 성격과 outbound principal, 데이터 분류, 비용, 승인 조건을 등록한다. 기본 거부 정책을 사용한다면 새로운 action이 승인되기 전에는 호출되지 않도록 한다. 도구 설명에도 부작용과 제약을 분명히 적지만, 설명 문장만으로 권한을 강제하지 않는다.

### 8. MCP 요청은 HTTP 200인데 대시보드 성공률이 99.9%다

정책 거부가 JSON-RPC 본문에 들어가면 전송 성공률과 업무 성공률의 차이가 커진다. 99.9%는 네트워크가 요청을 잘 전달했다는 뜻일 수 있지만 사용자가 작업을 완료했다는 뜻은 아니다. 대시보드에서 `transport_success`, `rpc_success`, `tool_execution_success`, `task_completed`를 다른 그래프로 둔다. 정책 거부는 보안 통제가 작동한 사건이면서 사용자 과제는 완료되지 않은 사건이다. 두 의미를 함께 기록해야 안전팀과 제품팀이 같은 지표를 다르게 해석하는 문제를 줄인다.

### 9. 출력 억제 뒤 에이전트가 같은 결제 요청을 반복한다

사용자에게 결과가 보이지 않아도 결제 API가 이미 성공했을 수 있다. 이 경우 즉시 재호출하면 중복 결제 위험이 있다. 백엔드에 idempotency key를 제공하고, 결과가 억제되거나 타임아웃되면 결제 상태 조회로 확정해야 한다. 에이전트에게 도구 응답이 ‘오류’로 보이더라도 ‘실행 안 됨’과 같은 뜻은 아니라는 상태 계약을 제공한다. 결제·메일 발송·권한 변경·배포 같은 작업은 같은 규칙이 필요하다. 비용·안전 정책의 성공을 부작용 없는 실행과 혼동하지 않는 대표 사례다.

### 10. HyperPod 훈련 폼의 Public 소유권으로 팀원이 작업을 삭제했다

AWS 원문에서 `Public`은 같은 namespace의 사용자가 stop·edit·delete할 수 있는 선택이다. 공유 namespace에서 편리하지만 장기 훈련이 중단될 위험도 있다. 작업 생성자는 데이터와 checkpoint의 중요도에 따라 `OwnerOnly`를 선택하고, 팀 공동 운영이 필요한 경우에는 별도의 운영 권한·승인 프로세스를 둘 수 있다. 삭제 사건이 났다면 누가 언제 어떤 이유로 삭제했는지 audit trail을 보고, checkpoint가 살아 있는지 확인한다. UI 옵션 이름만 보고 ‘공개 데이터’ 또는 ‘외부 공개’를 뜻한다고 오해하지 않는다. 여기서 공개 범위는 namespace 내부의 작업 관리 권한이다.

### 11. HyperPod Queue에서 긴급 작업의 priority를 높였지만 시작되지 않는다

우선순위는 자원 배분의 순서를 바꿀 수 있지만 물리 GPU를 즉시 생성하지는 못한다. 필요한 인스턴스 유형이 없거나, quota가 막혔거나, node가 준비되지 않았다면 높은 priority도 대기한다. Queue의 표시와 Kubernetes event, node 상태, quota를 함께 확인한다. 긴급 작업이 계속 대기한다면 다른 작업을 중지할지, 별도 capacity를 예약할지, 리소스 요구를 줄일지 판단해야 한다. 우선순위를 반복해서 올리는 것은 원인을 해결하지 못하고 다른 팀의 예측 가능성만 낮출 수 있다.

### 12. Studio의 메트릭이 비어 있는데 클러스터는 분명 작업 중이다

원문은 HyperPod Observability add-on과 CloudWatch Observability EKS add-on 등의 전제를 적는다. 화면이 비었다면 작업이 없다는 결론 전에 add-on 설치·권한·수집 상태·지연·지원 리전을 확인한다. Kubernetes에서 pod가 실행 중이라는 사실과 Prometheus·CloudWatch에 데이터가 들어왔다는 사실은 별개다. `last_collected_at`과 `last_displayed_at`을 기록하면 수집 공백인지 렌더링 문제인지 좁힐 수 있다. 조직 보고에서 빈 값을 사용량 0이나 장애 0으로 채우지 않는다.

### 13. 훈련 작업은 성공했는데 배포된 모델 성능이 나쁘다

프로세스 종료 코드 0은 훈련 절차의 기술적 성공이지 제품 품질의 성공이 아니다. dataset 버전, 검증셋 성능, 모델 artifact hash, 추론 전처리, serving image, 사용자 요청의 실제 분포를 대조한다. Studio가 작업 제출과 배포를 쉽게 만들수록 ‘버튼이 성공했으니 모델도 승인’이라는 단계를 경계해야 한다. 모델 등록·승인·배포 사이에 품질 기준을 명시하고, 배포 뒤에는 실제 트래픽의 오류율과 품질 지표를 관측한다. 문제가 생기면 훈련을 바로 다시 돌리기 전에 artifact와 serving의 불일치를 확인한다.

### 14. 프리뷰 요금이 바뀌었는데 비용 모델은 그대로다

Microsoft 원문은 Foundry hosted agent의 별도 청구가 미리보기 시작에는 없지만 미리보기 중 시작될 예정이라고 말한다. 가격 공지와 실제 청구 항목을 담당자가 추적해야 한다. 클러스터 비용은 이미 발생한다. PoC의 ‘현재 요금’을 장기 원가로 고정하면 출시 뒤 가격 판단이 틀린다. ADR에 가격 확인일, 현재 청구 항목, 미확정 항목, 재검토 시점을 둔다. 공급사의 미리보기 조건이 바뀔 때 아키텍처 결정을 재검토할 수 있도록 해 두면 예기치 않은 비용 증가를 줄일 수 있다.

### 15. ‘자체 AKS’와 ‘단일 Gateway’를 같이 도입했으니 경계가 단순해졌다

사용자의 시각에서는 접속점이 단순할 수 있다. 운영의 경계는 오히려 더 많아진다. Foundry 관리면에서 AKS로 가는 제어 경로, AKS에서 모델과 Gateway로 가는 데이터 경로, Gateway inbound 인증, target별 outbound 인증, Policy 판단, 백엔드 API의 scope 검증을 모두 이해해야 한다. 다이어그램 한 장에 전체를 뭉개지 말고 요청·관리·감사 경로를 다른 색으로 그린다. 정상 경로만이 아니라 토큰 만료, 정책 거부, node 부족, 백엔드 타임아웃 경로도 표시한다. 구체적인 실패 경로가 없는 아키텍처도는 운영 문서로 불완전하다.

### 16. 민감한 내용의 로그를 줄였더니 사고 조사도 어렵다

HTTP target의 Gateway 로그가 요청 body를 기록하지 않는다는 AWS 설명처럼, 모든 곳에 원문이 남는 것은 아니다. 그렇다고 조사 가능성을 위해 무제한 원문 로깅을 켜는 것도 위험하다. 정책 ID, 평가 필드 이름, 판정, 요청·세션·operation ID, 데이터 분류, 모델·코드 버전, 책임 principal을 구조화해 남긴다. 필요한 경우에만 제한된 기간의 원문 샘플을 별도 보관하고 접근을 기록한다. 프라이버시와 감사는 대립 목표가 아니라 **어떤 증거를 어느 권한에 제공하는가**의 설계 문제다.

### 17. 도구 인증은 정상이지만 사용자가 허용하지 않은 리포지터리에 PR이 생겼다

3LO 토큰이 사용자 권한 안의 여러 리포지터리에 접근할 수 있어도, 이번 작업의 사용자 의도가 특정 리포지터리만 가리켰을 수 있다. OAuth permission은 가능한 최대 권한이고, 작업별 승인 범위는 그보다 좁다. 에이전트가 추론한 저장소를 PR 생성 전에 보여 주거나, 서버 측에서 요청 컨텍스트의 허용 저장소와 호출 인자를 비교해야 한다. Gateway의 인증 성공이 사용자 의도 일치의 증거가 아니라는 점을 분명히 한다. 특히 여러 조직의 저장소가 한 사용자 계정에서 보일 때 실수 비용이 커진다.

### 18. 정책을 도입했는데도 프롬프트 인젝션이 도구를 실행했다

콘텐츠 필터는 특정 입력·출력 필드와 정책 규칙을 평가한다. schema path가 잘못됐거나, 공격 텍스트가 검사하지 않은 첨부·메타데이터·다른 tool output에 들어오면 기대한 보호가 이뤄지지 않을 수 있다. 또 ‘위험한 문장 감지’와 ‘사용자 의도에 맞는 도구 권한 판단’은 다른 문제다. 정책이 강제하는 범위를 확인하고, 도구별 권한·출처 격리·작업 목표 검증을 병행한다. 데모에서 특정 문장을 막았다는 사실로 모든 형태의 프롬프트 인젝션을 막는다고 선언하지 않는다.

### 19. 한 팀의 긴 훈련이 추론용 GPU를 잡아 서비스 지연이 발생한다

훈련과 추론을 같은 클러스터에서 관리하면 자원 활용률을 높일 수 있지만, 고객 응답성을 위한 추론 capacity를 배치 훈련이 잠식할 수 있다. priority class, quota, 전용 node pool 또는 최소 보장량 가운데 어떤 제어를 쓸지 정한다. 작업의 평균 GPU 활용률만 보면 고객 요청의 p95 지연 악화를 놓칠 수 있다. Queue 우선순위 변경은 문제를 임시로 완화할 수 있지만, 지속적인 추론 SLO에는 예약 용량과 자동 확장 정책이 필요할 수 있다. 이는 Studio 기능 자체의 결함이 아니라 공유 자원 설계의 문제다.

### 20. 세 공급사 기능을 섞은 PoC가 성공했지만 운영 인력이 없다

데모의 성공은 각 제품의 정상 경로가 작동했다는 증거다. 운영에는 AKS와 Kubernetes, OAuth·IAM, 정책 schema, CloudWatch·Prometheus, CI/CD, 모델 품질을 이해하는 책임자가 필요하다. 한 명이 모두 전문가일 필요는 없지만 사고 호출 순서와 소유자는 명확해야 한다. 기술 선택을 확정하기 전에 한 달간 장애·권한 변경·모델 배포·가격 확인에 필요한 시간을 추정한다. 운영 인력이 부족하다면 기능을 줄이거나 더 관리형인 옵션을 택하는 것이 더 안전하고 경제적일 수 있다.

## 오늘의 결론

Microsoft의 자체 AKS hosted agents는 **관리형 에이전트 경험과 고객 운영 컴퓨트의 절충점**을 만들었다. 하지만 클러스터·네트워크·이미지·용량의 고객 책임과 미리보기 제한이 분명하다. AWS의 AgentCore Gateway 사례는 MCP endpoint를 하나로 묶어도 **사용자 OAuth, 기계 OAuth, IAM의 권한 주체는 합쳐지지 않는다**는 점을 보여 준다. 같은 AWS의 Policy 사례는 콘텐츠 판정이 agent 코드 밖에서 가능하다는 이점과 함께 **실행 전 차단과 실행 후 출력 억제의 차이**, **HTTP와 MCP 오류 표면의 차이**를 드러낸다. HyperPod Studio는 Kubernetes 조작의 장벽을 낮추지만 **operator·add-on·권한·자원 배분의 책임을 없애지 않는다**.

따라서 오늘의 실무 판단은 ‘어느 회사가 에이전트를 더 쉽게 만든다’가 아니라, **각 추상화 아래 남는 책임을 팀이 명확히 소유할 수 있는가**다. 실행 위치, 권한 주체, 정책 판정 시점, 원본 관측 신호를 설계 문서와 테스트에 나란히 적으면, AI 에이전트의 편리함을 운영 가능한 서비스로 바꾸는 데 필요한 공백이 보인다.

## 공식 소스 링크와 검증 범위

1. [Microsoft Foundry 개발자 블로그 — Hosted agents on your own AKS cluster, in public preview](https://devblogs.microsoft.com/foundry/hosted-agents-on-your-own-aks-public-preview/) — 2026-12-07. 기능·공유 책임·전제조건·미리보기 과금 설명의 1차 출처.
2. [Microsoft Learn — Hosted agent on your own AKS cluster (preview)](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agent-own-aks) — 기능 범위와 제한의 공식 문서.
3. [AWS Machine Learning Blog — Unify multi-service authentication for AI agents with AgentCore Gateway](https://aws.amazon.com/blogs/machine-learning/unify-multi-service-authentication-for-ai-agents-with-agentcore-gateway/) — 2026-12-07. 3LO·2LO·IAM, MCP 버전, resource server scope의 출처.
4. [AWS Machine Learning Blog — Enforce content safety with guardrails with Policy in Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/enforce-content-safety-with-guardrails-with-policy-in-amazon-bedrock-agentcore/) — 2026-12-07. 입력·출력 정책, HTTP/MCP 응답, 로그 차이의 출처.
5. [AWS Machine Learning Blog — Introducing training, model deployment, and observability capabilities for SageMaker HyperPod EKS in SageMaker Studio](https://aws.amazon.com/blogs/machine-learning/introducing-training-model-deployment-and-observability-capabilities-for-sagemaker-hyperpod-eks-in-sagemaker-studio/) — 2026-12-07. Studio 폼·YAML preview·관측·큐·전제조건의 출처.
6. [AWS 공식 Machine Learning Blog RSS](https://aws.amazon.com/blogs/machine-learning/feed/) — 위 AWS 세 글의 제목·발행 시각·본문을 대조한 공식 피드.
7. [Microsoft Foundry 블로그 인덱스](https://devblogs.microsoft.com/foundry/) — 12월 7일 글의 게시 여부를 확인한 공식 인덱스.

**검증 범위:** 이 글은 공개된 공급사 발표·공식 피드의 서술을 기반으로 작성했다. 자체 계정에서 Foundry, AgentCore, HyperPod를 배포해 성능·가격·정책 효과를 재현했다고 주장하지 않는다. 파일럿 순서와 운영 표는 공식 기능 보증이 아니라 원문에서 파생한 설계 제안이다. 지원 리전·미리보기 접근·요금·정책 동작은 배포 시점의 최신 문서를 다시 확인해야 한다.
