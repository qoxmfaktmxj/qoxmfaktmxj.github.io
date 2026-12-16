---
layout: post
title: "Next.js Multi-Zones 운영 설계: 경로 소유권, 정적 자산, 배포 경계를 한 도메인에서 분리하기"
date: 2026-12-16 11:40:00 +0900
categories: [nextjs]
tags: [study, nextjs, multi-zones, micro-frontends, rewrites, asset-prefix, deployment, app-router, routing]
permalink: /nextjs/2026/12/16/study-nextjs-multi-zones-routing-assets-deployment.html
---

## 문제: 앱은 분리했는데 사용자에게는 하나의 사이트여야 한다

서비스가 커지면 마케팅 사이트와 로그인 후 대시보드, 블로그가 서로 다른 배포 주기를 갖게 된다. 세 영역을 한 Next.js 앱에 두면 공통 UI와 이동은 편하지만, 작은 변경에도 전체 앱을 빌드·배포해야 한다. 반대로 앱을 분리하고 각각 다른 서브도메인에 두면 배포는 쉬워져도 공개 URL, 로그인, 분석, 검색 색인 같은 계약이 바뀐다.

Multi-Zones는 **하나의 공개 도메인 아래 경로 집합을 여러 앱이 나누어 소유하는 방식**이다. 예를 들어 `example.com/blog/*`는 블로그 앱, `/dashboard/*`는 대시보드 앱, 나머지는 메인 앱이 처리한다. 공식 가이드는 각 zone을 독립적인 Next.js 앱으로 설명하고, 다른 프레임워크로 만든 앱을 같은 도메인의 일부 경로에 둘 수도 있다고 한다. 따라서 이것은 특정 컴포넌트 라이브러리를 공유하는 기능이 아니라 **HTTP 요청의 소유권과 배포 단위를 나누는 아키텍처**다.

이 글은 App Router 서비스를 분리할 때 다음 질문에 답한다.

1. 어떤 경로를 별도 zone으로 분리해야 하는가?
2. 공개 경로와 내부 앱 주소를 어떻게 매핑하는가?
3. 여러 앱의 `/_next` 자산이 충돌하지 않게 하려면 무엇이 필요한가?
4. zone 간 링크·쿠키·Server Actions는 어떻게 다뤄야 하는가?
5. 독립 배포 중 부분 장애와 롤백을 어떻게 검증하는가?

예시는 **2026년 12월에 확인한 Next.js 공식 Multi-Zones 문서**를 기준으로 한다. 실제 프로젝트의 Next.js 버전과 호스팅 플랫폼에서 동일한 동작을 검증해야 한다.

---

## 1. 분리 기준은 팀 조직도보다 탐색 흐름이다

공식 문서는 같은 zone 안의 페이지 이동을 **soft navigation**, zone을 넘는 이동을 **hard navigation**으로 구분한다. 후자는 현재 문서를 내리고 새 앱의 HTML·JS·CSS를 다시 받는다. 따라서 `상품 목록 → 상품 상세 → 장바구니`처럼 자주 이어지는 경로를 팀 소유권만 보고 서로 다른 zone으로 쪼개면 전환마다 전체 문서 탐색이 발생한다.

처음에는 다음 표로 경로를 분류하는 것이 좋다.

| 후보 경로 | 별도 zone에 유리한 경우 | 같은 zone에 둘 이유 |
|---|---|---|
| `/blog/*` | 콘텐츠 배포 주기·기술 스택이 다르고 앱 내 왕복이 드묾 | 블로그에서 상품 상세로 매번 왕복함 |
| `/dashboard/*` | 인증·데이터·릴리스 책임이 독립적임 | 공개 영역과 긴밀한 클라이언트 상태를 공유함 |
| `/checkout/*` | 별도 운영·장애 격리가 중요함 | 상품·장바구니와 이동이 잦아 문서 재탐색 비용이 큼 |

이 표의 판단은 성능 수치가 아니라 **트래픽 흐름과 장애 경계에 대한 설계 가설**이다. 실제 클릭 경로와 Web Vitals, 빌드 시간, 배포 빈도, 장애 이력을 측정해 결정해야 한다. Multi-Zones는 모든 앱을 자동으로 빠르게 만들지 않는다. 공식 문서가 말하는 이점은 각 앱의 크기를 줄이고, 관련 없는 코드를 다른 빌드에서 제거하며, 독립 배포를 가능하게 한다는 점이다. 대신 zone 간 전환 비용과 공통 계약 관리 비용을 새로 부담한다.

분리하기로 했다면 소유권 표를 먼저 고정한다.

```text
공개 URL                  소유 zone       내부 origin
/                         main            http://main:3000
/pricing                  main            http://main:3000
/blog                     blog            http://blog:3001
/blog/*                   blog            http://blog:3001
/blog-static/*            blog            http://blog:3001
/dashboard                dashboard       http://dashboard:3002
/dashboard/*              dashboard       http://dashboard:3002
/dashboard-static/*       dashboard       http://dashboard:3002
```

`/blog`와 `/blog/:path+`를 별도로 적은 이유는 `:path+`가 **하나 이상의 하위 구간**을 뜻하기 때문이다. 루트 `/blog`는 이 패턴에 포함되지 않는다. 경로 표에는 HTML 페이지만이 아니라 정적 자산의 공개 경로도 포함해야 한다. 동일 경로를 두 zone이 소유하면 어느 앱이 응답할지 모호해진다. 공식 가이드 역시 zone 간 경로 고유성을 요구한다.

---

## 2. 공개 주소와 내부 목적지를 분리하는 rewrites

클라이언트는 `https://example.com/blog/post-1`에 접속하지만 실제 응답은 블로그 앱이 만든다. 메인 앱이 앞단 라우터가 되는 경우 Next.js의 외부 URL `rewrites`로 목적지를 숨길 수 있다. 공식 문서에서 rewrite는 브라우저 주소를 바꾸지 않는 URL 프록시이며, redirect와 다르다.

```js
// main/next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  async rewrites() {
    const blog = process.env.BLOG_ORIGIN
    const dashboard = process.env.DASHBOARD_ORIGIN

    if (!blog || !dashboard) {
      throw new Error('Zone origin is required')
    }

    return [
      { source: '/blog', destination: `${blog}/blog` },
      { source: '/blog/:path+', destination: `${blog}/blog/:path+` },
      {
        source: '/blog-static/:path+',
        destination: `${blog}/blog-static/:path+`,
      },
      { source: '/dashboard', destination: `${dashboard}/dashboard` },
      {
        source: '/dashboard/:path+',
        destination: `${dashboard}/dashboard/:path+`,
      },
      {
        source: '/dashboard-static/:path+',
        destination: `${dashboard}/dashboard-static/:path+`,
      },
    ]
  },
}

module.exports = nextConfig
```

프로덕션에는 실제 zone origin을 넣고 로컬에서는 `http://localhost:3001`, `http://localhost:3002` 같은 주소를 넣는다. **목적지 주소는 공개 URL이 아니라 해당 zone이 직접 제공하는 URL**이어야 한다. zone 앱 자체가 `/blog` 경로를 처리하지 못하는데 앞단 rewrite만 `/blog`로 보내면 404가 된다.

`rewrites()`를 배열로 반환하면 공식 문서상 파일시스템의 정적 파일·페이지 확인 이후, 동적 라우트 확인 전에 적용된다. 메인 앱에 `/blog`라는 정적 페이지나 public 파일이 생기면 예상과 다른 앱이 응답할 수 있다. 따라서 분리 경로를 메인 앱에서 제거하고 CI에서 경로 소유권 중복을 검사하는 것이 안전하다. 반드시 기존 파일보다 앞서 라우팅해야 하는 마이그레이션에서는 `beforeFiles` 규칙을 별도로 검토한다. 이는 파일시스템 검사보다 앞서 적용되므로 잘못 쓰면 기존 페이지를 덮어쓴다.

앞단이 Next.js일 필요는 없다. CDN·리버스 프록시가 같은 경로표를 구현해도 된다. 단, **경로 규칙을 두 곳에 서로 다르게 복제하지 않도록** 배포 구성을 단일 소스로 관리한다. 트래픽 일부를 기능 플래그로 다른 zone으로 보내는 동적 선택이 필요하면 공식 가이드는 Proxy를 대안으로 제시하지만, 고정 경로 라우팅에는 rewrites를 권장한다. 동적 분기 자체도 관측·롤백 대상이 되므로 단순 분리에는 추가하지 않는다.

### 경로 경계에서 흔한 실패

- `/blog/:path+`만 선언해 `/blog`가 메인 앱의 404로 떨어진다.
- `/blog-static/*`를 누락해 HTML은 200인데 JS·CSS가 404다.
- 메인 앱의 `/blog/[slug]`가 남아 있어 일부 경로만 예전 페이지로 간다.
- 내부 origin에 잘못된 프로토콜이나 경로를 넣어 rewrite가 실패한다.
- zone 앱이 `basePath`를 쓰는데 rewrite 목적지에 경로가 중복된다.

`curl -I`에서 첫 HTML이 200이라고 끝이 아니다. 브라우저가 실제 요청하는 자산 URL과 form POST까지 같은 경로표로 도달하는지 확인해야 한다.

---

## 3. `assetPrefix`는 앱 경로가 아니라 Next.js 자산 경로를 격리한다

여러 앱이 한 도메인에 있으면 각 앱이 생성한 `/_next/static/...` 요청을 어느 origin에 보낼지 모호하다. 블로그 zone에 고유한 `assetPrefix`를 주면 Next.js가 JS·CSS 자산 URL에 접두사를 붙인다.

```js
// blog/next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  assetPrefix: '/blog-static',
}
module.exports = nextConfig
```

대시보드 앱은 별도의 `/dashboard-static`을 사용한다. 메인 앱은 기본 경로 `/_next/...`를 그대로 쓸 수 있다. 앞단 rewrite는 `/blog-static/:path+` 요청을 블로그 origin으로 보내야 한다. **HTML이 내보낸 자산 URL → 앞단 규칙 → 실제 zone의 자산 응답**이 한 체인이다.

공식 Multi-Zones 문서는 Next.js 15 이전 버전에서는 zone 내부에 `assetPrefix/_next/...`를 다시 `/_next/...`로 바꾸는 rewrite가 필요할 수 있었고, Next.js 15에서는 더 이상 필요하지 않다고 설명한다. 혼합 버전으로 운영한다면 옛 zone만 해당 규칙을 검토하고, 무조건 최신 예제를 오래된 앱에 복사하지 않는다.

`assetPrefix`를 `/blog`로 잡아 앱의 공개 경로와 섞는 것은 피한다. 정적 자산 경로를 분리하는 설정일 뿐 **페이지의 URL 기준 경로를 바꾸는 설정이 아니기 때문**이다. `basePath`는 앱 전체를 `/docs` 같은 하위 경로에 호스팅할 때 쓰며, 링크에 자동 반영되고 빌드 시 클라이언트 번들에 포함된다. 따라서 `basePath`를 바꾸려면 재빌드가 필요하다. Multi-Zones의 경로 분할에는 `assetPrefix`와 앞단 라우팅을 먼저 설계하고, `basePath`는 그 앱 자체가 하위 경로 배포를 요구할 때 별도로 검토한다.

또한 공식 `assetPrefix` 문서는 이 설정이 `/_next/static`의 JS·CSS에 적용되지만 `public/` 폴더 파일에는 적용되지 않는다고 명시한다. 예컨대 블로그 앱의 `<img src="/logo.svg">`는 메인 앱의 `/logo.svg`로 갈 수 있다. 공개 파일은 명시적으로 고유 경로를 쓰거나, 공통 자산 CDN·공유 패키지로 옮기고, 이미지 최적화 엔드포인트도 실제 응답 경로를 브라우저 네트워크 탭에서 확인한다. 모든 정적 파일이 자동 격리된다고 가정해서는 안 된다.

---

## 4. zone 간 링크는 문서 이동을 명시한다

같은 zone 안에서는 `next/link`가 적절하다. 다른 zone으로 넘어갈 때는 공식 가이드가 일반 `<a>`를 권장한다. 상대 경로를 `<Link>`로 작성하면 Next.js가 자신의 앱 안에서 prefetch·soft navigation을 시도할 수 있는데, 목적지는 다른 앱이 소유한다.

```tsx
// blog 앱 안의 글 목록 → 글 상세: 같은 zone
import Link from 'next/link'

export function BlogLinks() {
  return (
    <nav>
      <Link href="/blog/architecture">아키텍처 글</Link>
      <a href="/dashboard">대시보드로 이동</a>
    </nav>
  )
}
```

`<a>`를 쓴다고 사용자 경험을 포기하는 것은 아니다. 다른 zone은 어차피 별도의 앱 번들과 문서를 로드해야 하므로 이 경계를 정직하게 표현하는 것이다. 다만 자주 함께 쓰는 두 화면 사이에서 hard navigation이 반복된다면 링크를 최적화하기 전에 zone 분리 자체를 재검토한다.

서로 다른 앱이 같은 도메인에 놓이면 `Path=/` 쿠키를 함께 볼 수 있다. 이것이 **인증과 권한을 자동 공유한다는 뜻은 아니다.** 쿠키 이름·도메인·Path·SameSite·Secure 정책을 명시하고, 각 zone의 서버가 매 요청마다 세션과 권한을 독립적으로 검증해야 한다. 한 zone의 Client Component 상태나 React context는 다른 zone의 hard navigation 후 유지되지 않는다. 인증 상태를 브라우저 전역 메모리만으로 관리했다면 이동 시 사라진다.

Server Actions를 쓰는 zone에는 origin 비교도 중요하다. 공식 문서는 Next.js가 요청의 `Origin` host와 `x-forwarded-host`(없으면 `host`)를 비교하며, 불일치 시 기본적으로 거절한다고 설명한다. 앞단 프록시가 공개 host를 올바르게 전달하면 별도 허용 목록이 필요 없을 수 있다. 내부 host로 전달되어 비교가 실패하면 **브라우저 주소창의 공개 host**를 `experimental.serverActions.allowedOrigins`에 정확히 추가한다.

```js
// dashboard/next.config.js — 실제 프록시 헤더를 확인한 뒤 필요할 때만
const nextConfig = {
  assetPrefix: '/dashboard-static',
  experimental: {
    serverActions: {
      allowedOrigins: ['example.com'],
    },
  },
}
module.exports = nextConfig
```

이 설정은 권한 부여가 아니라 origin 검사 예외다. 도메인을 무작정 와일드카드로 넓혀 문제를 숨기지 말고, 우선 프록시의 `Host`·`X-Forwarded-Host` 전달을 확인한다. 개발 터널의 접근 허용 설정인 `allowedDevOrigins`와도 목적이 다르다.

---

## 5. 독립 배포는 독립 계약 검증을 요구한다

앱을 분리하면 블로그와 대시보드를 따로 롤백할 수 있다. 하지만 공통 헤더·쿠키·디자인 토큰·공유 라이브러리·라우팅 규칙은 여전히 함께 진화한다. 독립 배포를 안전하게 하려면 **호환 가능한 계약을 먼저 배포하고, 소비 앱을 뒤따라 배포하는 순서**가 필요하다.

예를 들어 `/blog-static` 경로를 새로 도입한다면 다음 순서가 안전하다.

1. 앞단 라우터에 `/blog-static/*` 규칙을 추가하고 아직 사용하지 않는 상태로 배포한다.
2. 새 `assetPrefix`를 포함한 블로그 앱을 배포한다.
3. HTML에서 실제로 새 자산 경로가 나오고 200 응답하는지 확인한다.
4. 구 버전 HTML을 캐시한 사용자가 이전 자산을 요청할 수 있으므로, 구 빌드의 자산 유지 기간과 CDN 캐시 정책을 확인한 후 제거한다.

순서를 거꾸로 하면 새 HTML은 즉시 `/blog-static/_next/...`를 요청하지만 앞단 라우터가 아직 모르는 경로라 404가 난다. 자산은 해시 파일명으로 배포되더라도 **HTML과 해당 빌드의 정적 자산은 한 묶음**으로 취급해야 한다. 캐시·롤백 기간이 끝나기 전 옛 자산을 지우면 예전 HTML을 열어 둔 사용자나 캐시에서 문제가 재현될 수 있다.

공통 UI나 API client를 패키지로 공유할 수 있지만 배포 시점이 다르다는 사실은 그대로다. 공유 패키지 변경이 모든 zone에 동시에 반영된다고 가정하면 안 된다. 하위 호환 가능한 API 계약과 버전 범위를 유지하고, 호환이 깨지는 변경은 기능 플래그 또는 단계적 전환으로 관리한다. 공식 가이드도 서로 다른 zone의 릴리스 시점이 다를 수 있으므로 기능 플래그를 함께 고려하라고 안내한다.

운영 관측에는 최소한 다음 차원이 필요하다.

- **요청 차원:** 공개 경로, 처리 zone, 내부 origin, 상태 코드, 응답 시간
- **릴리스 차원:** zone별 커밋·빌드 ID, 앞단 라우팅 규칙 버전
- **브라우저 차원:** zone 간 문서 탐색, JS·CSS 404, hydration·CSP 오류
- **업무 차원:** 로그인 후 복귀 경로, 장바구니·설정 저장 등 주요 흐름의 성공률

같은 도메인에 있으니 문제가 하나처럼 보이지만, 원인은 메인 라우터·zone 앱·자산 CDN·인증 서비스 중 어디든 있을 수 있다. 로그에서 처리 zone을 식별할 수 있어야 장애를 빠르게 좁힌다.

---

## 6. 로컬과 배포 환경에서 검증할 최소 시나리오

아래는 결과 수치가 아니라 **검증 절차**다. 포트와 주소는 예시다.

```bash
# 메인 앱 3000, 블로그 3001, 대시보드 3002가 켜진 상태
curl -I http://localhost:3000/blog
curl -I http://localhost:3000/blog/architecture
curl -I http://localhost:3000/dashboard
curl -I http://localhost:3000/blog-static/_next/static/실제-파일명.js
```

마지막 요청은 임의 파일명이 아니라 `/blog` HTML이 실제로 참조한 자산 URL로 바꿔야 한다. 브라우저 개발자 도구에서 JS·CSS·이미지 요청을 필터링해 404나 다른 zone 응답이 없는지 확인한다.

| 검증 항목 | 기대 결과 | 실패하면 볼 지점 |
|---|---|---|
| `/blog`, `/blog/post-1` 직접 진입 | 둘 다 blog zone 응답 | 루트 rewrite 누락, 목적지 경로 |
| blog → blog 링크 | 앱 내부 이동 | 링크 href, blog 라우트 |
| blog → dashboard 링크 | 새 문서로 이동, 세션 유지 | `<a>` 사용, 쿠키·리다이렉트 |
| 블로그 HTML의 JS·CSS | 모두 blog 자산 응답 | `assetPrefix`, 앞단 정적 자산 rewrite |
| 대시보드 저장 폼 POST | 정상 처리 또는 명시적 권한 오류 | Origin·forwarded host, Server Action 설정 |
| 한 zone 장애 | 해당 경로만 영향 범위 확인 | 앞단 timeout, fallback 정책, 모니터링 |
| 한 zone 롤백 | HTML과 대응 자산이 함께 접근 가능 | 빌드별 자산 보존·CDN 캐시 |

가능하면 각 zone의 health check를 내부 origin에서 직접 확인하고, 공개 도메인을 통한 주요 경로도 별도로 확인한다. 내부 health check만 통과하면 rewrite 오류를 놓친다. 반대로 공개 페이지 한 개만 확인하면 자산이나 POST 경로가 빠질 수 있다. 배포 파이프라인에서는 **새 릴리스의 smoke test를 통과한 뒤 트래픽을 전환**하고, zone별 롤백 절차를 문서화한다.

### 피해야 할 설계상의 지름길

- 모든 페이지를 zone으로 잘게 나눠 빌드 시간만 최적화한다: 잦은 hard navigation과 계약 관리가 더 큰 비용이 될 수 있다.
- 앞단 200만 보고 배포 성공으로 판정한다: HTML과 자산, POST를 별도로 검증해야 한다.
- `assetPrefix`를 `basePath`와 같은 개념으로 취급한다: 적용 대상과 빌드 영향이 다르다.
- 프록시 오류를 `allowedOrigins: ['**.example.com']`처럼 넓은 예외로 덮는다: 실제 forwarded host와 보안 경계를 먼저 확인한다.
- 공유 패키지를 쓴다는 이유로 동시 배포를 가정한다: 독립 릴리스의 호환성 계약이 필요하다.

## 결론

Multi-Zones의 핵심은 앱을 여러 개 띄우는 것이 아니라 **경로 소유권, 정적 자산 주소, 브라우저 탐색 방식, 배포·롤백 계약을 하나의 공개 도메인에서 일관되게 유지하는 것**이다. 자주 함께 탐색하는 화면은 같은 zone에 두고, 분리가 필요한 경로는 단일 소유자를 정한다. 그다음 공개 경로 rewrite와 zone별 `assetPrefix`를 맞추고, zone 간 링크는 문서 이동으로 표현한다. 마지막으로 HTML뿐 아니라 자산·폼 POST·로그인·롤백까지 확인해야 독립 배포의 이점이 실제 운영 안정성으로 이어진다.

## 근거 문서

- [Next.js: Multi-Zones](https://nextjs.org/docs/app/guides/multi-zones)
- [Next.js: rewrites](https://nextjs.org/docs/app/api-reference/config/next-config-js/rewrites)
- [Next.js: assetPrefix](https://nextjs.org/docs/app/api-reference/config/next-config-js/assetPrefix)
- [Next.js: basePath](https://nextjs.org/docs/app/api-reference/config/next-config-js/basePath)
- [Next.js: serverActions configuration](https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions)
