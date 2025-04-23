# **📌 사전 고려 사항**

### ▶️ **우리 서비스, Kakaobase의 기능과 특징을 기준으로 보았을 때 가장 적합한 도구인가?**

**[우리의 서비스]**

카카오테크 부트캠프를 대상으로 하는 인스타그램 유사 커뮤니티

**[V1]**

1. 게시글 CR(U)D
2. 게시글 좋아요 등록/취소
3. 답글 CR(U)D
4. 로그인 / 회원가입 (+ 자동 로그인 / 이메일 인증)

**[V2]**

1. 마이페이지 수정 (프로필 등록 / 수정)
2. 마이페이지에서 내가 작성한 게시글/답글 목록 조회
3. 좋아요 목록 조회
4. 비밀번호 수정
5. 팔로우/팔로잉 기능
6. 회원 탈퇴
7. 게시글 신고 등록
8. 게시글 좋아요 누른 유저 목록 조회

**[V3] (소켓 중심)**

1. 채팅 텍스트/ 사진 전송 기능
2. 채팅방 목록 조회
3. 좋아요/댓글/팔로우 알림
4. 사용자/팀 간 깃허브 랭킹 구현

### ▶️ **새로운 도구 사용에 있어 러닝 커브를 극복하며 도전할 것인가? 또는 개발 속도를 고려하여 익숙함을 선택할 것인가?**

**[결정]**

새로운 도구 사용 도전

**[근거]**

FE 시장이 빠르게 변하는 만큼 트렌드를 파악하고 공부하여 개발자로서의 성장을 도모하기 위함.

### ▶️ **서비스 자체 성능, 속도 측면에서 최선의 도구는 무엇인가?**

---

# **📌 언어**

### ▶️ **사전 자료조사 (선택지 비교)**

| 비교 | Javascript | Typescript |
| --- | --- | --- |
| 생태계 | - 비교적 높은 점유율 (JetBrain2022 기준 65%) <br> - 광범위한 생태계 | - 비교적 낮은 점유율 (JetBrain2022 기준 34%) <br> - 급성장 중인 생태계 |
| 장점 | 타입 미지정에 따른 코드 유연성 <Br> 빠른 개발 속도 | Javascript 호환 가능 <Br> 컴파일 시점에 에러 확인 가능 <br>→ 손쉬운 디버깅 <br>→ 모든 JS 버그의 15%가 사전에 TS로 감지 가능 <br> 인터페이스 구현 가능 <br> 좋은 IDE 결합성 <br> VScode 툴 내부 : TS로 작성 <br> → TS 개발에 최적 <br>→ 개발 생산성 향상 <br> 기대되는 코드 입력 (자동완성) 지원 |
| 단점 | 컴파일 시점에 타입 에러 확인 불가능 <br> 인터페이스 구현 불가능 <br> → 공통 타입 설계가 비교적 어려움 <br> 비교적 어려운 유지보수성 (잠재적 버그, 코드 복잡성) | JS에 비해 비교적 러닝커브가 크게 존재 <br> 타입 지정에 따른 코드 생산성 하락 가능성 <br> 비교적 복잡한 설정 |
| 러닝커브 | 비교적 익숙함 | 처음 시도하는 언어 |

### ▶️ **결정적인 Typescript 선정 이유**

- 알림 타입, 채팅 데이터 등 실시간 데이터 패칭이 빈번한 서비스 → 필수적
    - “모든 JS 버그의 15%가 사전에 TS로 감지 가능”이라는 특징을 최대한 응용해야 함
        
        실시간 서비스 특성 상 어떤 오류가 어떻게 발생할지 예상하기 어려움
        
    - 개발자가 개발 시 발견하지 못한 오류를 런타임 중 발생하게 되면 사용자에게 오류를 보여주게 되면서 ux 하락
    - [대표 예시] [https://slack.engineering/typescript-at-slack/?utm_source=chatgpt.com](https://slack.engineering/typescript-at-slack/?utm_source=chatgpt.com)
        - 실시간 채팅, 알림, 유저 기반 서비스, 조건부 컴포넌트 등 유사한 부분이 많음
        - 타입스크립트로 바꾸면서 사용자 오류 피드백 50% 감소 사례 존재
- 마이페이지 같이 복잡한 조건부 컴포넌트가 있는 서비스
    - 복잡한 조건부가 존재하는 컴포넌트에서 특히 개발자가 모든 예외를 생각하기 쉽지 않음
    - 런타임에서 JS는 undefined, null, 오타, 불완전한 응답 등으로 UI가 깨지기 쉬움
    TS는 그걸 미리 강제하고, 자동 완성/추론/안정성까지 제공하여 유지보수까지 비교적 수월하게 가능.
    - 기획 단계에서 많은 예외 케이스를 작성해 두었지만 혹시 모를 가능성 대비가 필요
- 작지 않은 서비스 규모 / 짧지 않은 개발 기간 → 유지보수 중요
    - JS는 리팩토링 과정에서 예상치 못하게 발생하는 오류를 자동 감지하지 않음
        - camelCase 변수를 사용하지 않을 때 오류를 감지하는 것처럼 규칙 기반 검사는 진행하지만 결국 타입 체크는 하지 않음
        - vscode extension을 사용해도 오류를 자동 감지하지 못하는 문제는 극복할 수 없음
    - 자동완성 기능을 제공함으로써 코드 생산성 향상
    - 리팩토링/유지보수 과정에서 필수적

### ▶️ **버전 비교 (선택 : 5.4)**

| 5.1 | 5.2 ~ 5.3 | **5.4** | 5.5 ~ 5.7 | 5.8 |
| --- | --- | --- | --- | --- |
| - catch문 파라미터로 e를 목적에 맞게 사용 가능해짐 <br> - 이전 버전들은 수동처리 <br> → js, 리액트에서 e를 파라미터로 가진 catch문 구현이 익숙한 상황 <br><br> - narrowing으로 자동 처리해 주는 건 서비스 기능 구현에 집중하기 위해 필수 <Br><br> → 최소 5.1 이상이어야 함 | - 이때의 안정화 버전이 5.4 <br> → 5.4 전 버전들은 사용하지 않음 | - 이전 버전들의 안정화가 완료됨 <br> - 실무에서 많이 사용됨 <br> <br> - 리액트18과 기본 호환 <br> - next.js v14와 기본 호환 <br> - 실무 표준 webpack과 기본 호환 <br><br> → 5.8은 안정화됐지만 5.8과 기본적으로 호환하는 나머지 라이브러리들의 안정성 보장X <br><br> 정해진 일정 안에 최대 안정성과 생산성 <br> ts 내부 자체 버그에 시간을 쓰고 싶지 않음 | - 5.4 이후의 추가 기능들이 안정화되지 않아 사용하지 않음 | - 5.5~5.7을 안정화한 버전 <br><br> - React19와 호환 <br> → 하지만 리액트19 알파 상태 <br>→ **리액트 버전18 사용 예정**<br><br> - 리액트18과도 완전히 호환됨 <br> → 하지만 다운그레이드 호환임 <br> <br> - Turbopack과 가장 호환이 잘 됨 <br> → 실무에서 webpack을 주로 사용 <br> → webpack과도 호환됨 <br> 실무에서는 아직 webpack이 표준 <Br> → **webpack 사용 예정** <br> **[터보팩 배포 unstable]** <br> https://nextjs.org/docs/app/api-reference/turbopack#version-changes <br> <br> **호환성이 최적인 라이브러리들을 보았을 때 5.4가 합리적** <br> → 5,6명의 3개월 프로젝트로 보았을 때 5.4와의 성능 차이가 크게 보이지 않음 |

---

# **📌 프레임워크**

### ▶️ **사전 자료 조사 (선택지 비교)**

| 비교 | Next.js | React | Vanilla.js |
| --- | --- | --- | --- |
| SEO | - 서버에서 html을 만듦 <br> → 구글 이외 다른 검색엔진에서 효과 있음 <br><br> - 동적 SEO 쉬움 <br> - 리액트보다 SEO 설정 쉬움 <br><br> - 커뮤니티 서비스 특성상 사용자 유입과 리텐션이 중요 <br> → 검색이 잘 되고 카카오톡 공유 시 썸네일이 보이는 등 js(ts)가 실행되지 않아도 검색 결과가 보이는 것 중요 | - react-async-helmet 라이브러리로 가능 <br><br> - 그럼에도 <html> 내부는 여전히 비어있음 <br> - 동적 SEO에 대응 어려움 <br><br> **네이버 검색엔진 최적화 문서 내용 <Br> ”**대부분의 검색엔진은 표준 HTML 마크업을 사용하여 콘텐츠를 제공하는 것을 권장” <br> → 네이버에서 검색 안 될 수도 있음. | - html이기 때문에 큰 문제 없음 <br> - 동적 SEO에 대응하기는 어려움 |
| 코드 생산성 | - 자동 완성 기능이 많아 생산성이 더 높음 <br> - CSR, SSR 둘다 제공 → 혼용 방법이 어렵지 않음 <br> - 서비스 기능 개발에 집중 가능 | - 라우팅(`react-router`)과 SEO 설정(`helmet`) 등 별도 라이브러리 설정 필요 <br> → 개발자가 여러 인프라 역할까지 신경 써야 함 | - HTML, JS 분리 없이 직접 구현 <br> - 코드량 증가 시 컴포넌트 관리 어렵 <br> - 유지보수성 최악 <br> - 협업이 어려움 |
| 배포 호환성 | - 리액트의 문제가 애초에 발생하지 않음 | - 메인 페이지 이외 페이지를 링크로 접속할 때 not found 문제 발생 <br> → 해결가능하지만 별도 설정 필요 | - 리액트와 동일한 문제 발생 |
| 개인적 경험치 | - 한 번도 해 본 적 없음 <br> - 러닝 커브가 존재 | - 익숙함 | - 두 번의 경험 <br> - 기능이 늘어나면 생산성과 유지보수성 한계 명확함 <br> → 서비스 개발 이외 부분에 힘을 많이 싶지 않음 |

### ▶️ 자세한 성능 비교 (Lighthouse 테스트)

**NextJs**
<img width="783" alt="image" src="https://github.com/user-attachments/assets/fb8e9f03-7ddc-4b5a-95d8-f07d291cd9b5" />

**React**
<img width="789" alt="image 1" src="https://github.com/user-attachments/assets/017ab8be-2a04-4514-b1bf-f6c14fc714e1" />

**VanillaJs**
<img width="738" alt="image 2" src="https://github.com/user-attachments/assets/51e28049-52ae-449f-9f06-b867db109dfe" />

[비교 조건]

- 100개의 테스트 데이터 렌더링 - 동일한 이미지, 내용, 레이아웃, 스타일
- SEO 적용 O

| 종류 | Next.js | React | Vanilla.js |
| --- | --- | --- | --- |
| 테스트 차이점 | SSR | CSR | CSR |
| Lighthouse 비교 | First Contentful Paint : 0.2 s <br> Largest Contentful Paint : 0.5 s <br> Total Blocking Time : 60 ms <br> Cumulative Layout Shift : 0.099 <Br> Speed Index : 0.2 s <br><br> 98 - **Performance** <Br> 100 - **Accessibility** <br> 96 - **Best Practices** <Br> 100 - **SEO** | First Contentful Paint : 0.9 s <br> Largest Contentful Paint : 1.5 s <br> Total Blocking Time : 0 ms <br> Cumulative Layout Shift : 0.148 <br> Speed Index : 0.9 s <br><br> 88 - **Performance** <br> 100 - **Accessibility** <br> 96 - **Best Practices** <br> 92 - **SEO** | First Contentful Paint : 0.2 s <br> Largest Contentful Paint : 0.5 s <br> Total Blocking Time : 0 ms <br> Cumulative Layout Shift : 0 <br> Speed Index : 0.2 s <br><br> 100 - **Performance** <br> 100 - **Accessibility** <br> 96 - **Best Practices** <br> 100 - **SEO** |
| 성능 순위 | 2 | 3 | 1 |
| 이유 | - Vanilla.js와 점수가 동일 <br> - Vanilla.js보다 Performance 상세 점수가 미세하게 낮음 <br> (유의미할 정도는 아님) | - React 구조적 한계가 큼 <br> - 텍스트만 있을 땐 CLS, LCP 점수가 낮지 않지만 이미지가 들어간 후 낮아짐  <br> - SEO 렌더링 시점 (JS 실행 후) | - 프레임워크가 없어 가볍고 빠름 <br> - 최상의 초기 로딩 속도 |

### ▶️ 결론 (선택 : Next.js)

1. SEO
    - 현재로써는 카테부 한정 커뮤니티지만 추후 개발자 커뮤니티로의 확장성을 생각했을 때 “게시글 동적 SEO”는 사용자 유입에 중요
    - React, VanillaJS는 매우 복잡 → 서비스 기능 개발 이외 개발에 집중하는 시간이 늘어나는 단점
    - React로 작업할 경우 SEO 문제를 해결하는 데 예상 소요 시간
        
        
        | 작업 항목 | 설명 | 예상 소요 시간 |
        | --- | --- | --- |
        | **메타 태그 관리** | 각 페이지에 적절한 `<title>`, `<meta>` 태그 추가 | 1~2일 |
        | **라우팅 설정** | SEO 친화적인 URL 구조 구현 | 1~2일 |
        | **서버 사이드 렌더링(SSR) 도입** | Express.js 등으로 SSR 환경 구성 | 3~5일 |
        | **정적 사이트 생성(SSG)** | `react-snap` 등 도구를 활용한 정적 페이지 생성 | 2~3일 |
        | **OG 태그 및 소셜 미디어 미리보기 설정** | Facebook, Twitter 등에서의 미리보기 설정 | 1~2일 |
        | **robots.txt 및 sitemap.xml 생성** | 검색 엔진 크롤링을 위한 파일 생성 | 1일 |
        | **테스트 및 디버깅** | 다양한 시나리오에서의 SEO 테스트 및 수정 | 2~3일 |
        | **배포 환경 설정** | Nginx 등에서의 SSR 지원을 위한 설정 | 1~2일 |
        | **배포 후 테스트** | 배포 후 국내 사이트에서 SEO가 잘 적용되는지, 카카오톡 공유가 잘 되는지 확인 및 보완하는 과정 | 2일 |
        | **총합** |  | **약 14~22일** |
        
        → 서비스 기능 개발, 테스트, 배포까지 약 3개월의 기간 중 약 20%를 SEO 개발에 투자해야 하는 문제
        
        → NextJS가 SEO에 시간을 전혀 사용하지 않는 것은 아니지만 React에 비해 총 투자 시간이 4%로 줄 것으로 예상
        
2. 성능 차이
    - Lighthouse로만 비교했을 때 이미지를 포함한 100개의 데이터, 1개의 페이지로 간단한 테스트임에도 LCP, CLS에 유의미한 차이를 보였음
        - 물론 한 번에 12개의 데이터씩 호출하여 무한스크롤로 구현할 예정이지만 성능적으로 보았을 때 유의미한 결과를 낳은 테스트라고 생각
        - LCP 약 3배, CLS 약 1.5배의 차이
            
            → 사용자 리텐션에 있어 초기 로딩 속도는 중요
            
        - 리액트로도 SSR을 구현할 수 있지만 이 또한 추가 투자 시간이 필요
    - 이미지를 올리는 커뮤니티 특성, 하루에 짧은 여러 개의 글이 올라올 수 있다는 점
        - dcinside (좋은 예시는 아니지만 큰 커뮤니티로 참고할 만한 예시는 된다고 생각)

            ![bd956850-4b97-42dd-b73b-a45b84b7c7af](https://github.com/user-attachments/assets/1ecdd3bc-1817-47d6-93cb-75ab82fe7357)

            - 심지어 dcinside는 게시글 목록 화면에 이미지가 보이지 않음
        - 많은 게시글을 감당할 수 있는 SSR 구조의 성능을 선택하기로 함
    - vanilla.js로 next.js만큼의 성능 최적화를 하기 위해 예상 소요 시간
        
        
        | 최적화 항목 | 작업 내용 | 예상 소요 시간 |
        | --- | --- | --- |
        | **1. 폴더 기반 라우팅 구현** | CSR 라우팅 직접 구성 (e.g. `hashchange`, `popstate`, history API 등) | 2~3일 |
        | **2. SSR 구조 설계** | Node.js + Express 기반 서버 구성→ 각 URL에 대해 HTML 직접 생성 및 응답 | 5~7일 |
        | **3. 동적 SEO / OG 메타 삽입** | 게시글/댓글/프로필 정보에 따라 서버 렌더링 시 `<meta>` 삽입 구현 | 2~4일 |
        | **4. OG 테스트 및 대응** | 카카오톡, Slack, Facebook 공유 미리보기 테스트 및 fail 대응 | 2일 |
        | **5. 정적 HTML 미리 생성 (SSG)** | CDN 캐싱 및 HTML snapshot 생성 자동화 | 2일 |
        | **6. 이미지 최적화** | 이미지 Lazy Loading, WebP 변환, 사이즈 제한 처리 | 1~2일 |
        | **7. CSS 성능 최적화** | 사용하지 않는 CSS 제거 (PurgeCSS 직접 설정), Critical CSS inline | 1~2일 |
        | **8. 코드 스플리팅 / 모듈화** | 페이지 단위 chunk 설계, lazy load 직접 구현 | 2~3일 |
        | **9. robots.txt / sitemap.xml** | 직접 생성 및 URL 동기화 자동화 | 1일 |
        | **10. 배포 최적화** | nginx 설정, fallback 구성 (`try_files` 등) | 1~2일 |
        | **11. 소켓 서버 구성 + 초기 연결** | socket.io 서버 구성, 초기 렌더링 후 소켓 연결 처리 | 2~3일 |
        | **1.2 유닛 테스트 / 크롤러 대응 테스트** | SEO, OG 등 각 페이지 테스트 자동화 | 2일 |
        | 총합 |  | **22 ~ 33일 (4.5주 이상)** |
        - 우리의 개발 총 기간은 3개월 남짓
            
            → 1개월을 next.js 만큼의 성능 최적화에 힘을 쓰는 것은 비효율적
            
            → 코드 개발 실력 향상에 도움은 되겠지만 새로운 프레임워크에 익숙해 지는 데 시간 투자하는 것이 장기적으로 좋을 것
            
3. 실시간 데이터 패칭 / 조건부 렌더링이 많은 서비스 (채팅, 알림 / 마이페이지)
    - 실시간 소켓 통신 구조에선, 초기 접속 시 빠르게 마운트된 페이지에 소켓을 연결해야 함
        
        
        | 항목 | React CSR | Next.js |
        | --- | --- | --- |
        | 소켓 연결 타이밍 | JS가 실행되어 마운트 후 가능 (지연됨) <br> → 초기 메시지 누락, 렌더링 깜빡임 발생 | SSR로 초기 구조 렌더링된 상태에서 바로 연결 가능 <br> → 실시간 인터랙션이 더 안정적 |
        | 서버 상태 기반 조건부 렌더링 | `useEffect`로 사용자 로그인 여부에 대응 <br> → 조건을 늦게 판단함 <br> → 화면 깜빡임 | `server component`에서 사전 분기 가능 <br> → 깜빡임 없음 |
4. 서비스 확장성 & 유지보수
    - 기능이 많아지면 구조적 일관성과 재사용성이 중요
    
    | 항목 | React | Next.js |
    | --- | --- | --- |
    | 폴더 기반 라우팅 | 수동 관리 <br> router.jsx에 매번 직접 추가 | 자동 생성 + 폴더 구조 기반 |
    | SEO 메타 관리 | 페이지마다 직접 삽입 | `metadata` 구조화 지원 |
    | SSR/SSG/CSR 혼용 | SSR/SSG 별도 구현 | `fetch`, `generateStaticParams`로 자동 대응 <br> `use client` 로 CSR 바로 가능 |
    | 배포 시 문제 발생 | 새로고침 404 등 수동 처리 필요 <br> index.html에 fallback하도록 해야 함 | 없음 (경로 기반 SSR 구조) |

### ▶️ **버전별 특징 (선택 : v14.1)**

| 버전 | 상태 | 우리 TS 5.4 기준 호환성 | 문제점/선택 이유 |
| --- | --- | --- | --- |
| **13.x** | 오래됨 | 호환됨 | App Router 미지원, 기능 부족 |
| **14.0** | 안정화 시작 | 완전 호환 | 14.1 대비 개선점 적음 (Metadata 안정화 부족) <br> 다크모드 지원X |
| **14.1** | **안정화** | **가장 충돌 없이 완성도 높은 버전** | **App Router 사용 예정 <br> React 18 기반 유지 <br> 다크모드 지원 O** |
| **14.2** | 중간 단계 | TS 5.4에서 일부 기능 미완 | Server Actions 실험적 도입, generateMetadata 확장 불안정 |
| **14.3** | 실험적 혼재 | TS 5.4에서 타입 추론 이슈 있음 | React 19 대응 준비, 실험적 기능 혼합 → 구조 혼란 가능성 있음 |
| **15.0 ~ 15.3** | 최신 (불안정) | TS 5.4는 내부 일부 기능과 충돌 | React 19 + App Router 조합이 여전히 실험적 <br> (공식적으로도 experimental 언급), `use()`, `useOptimistic()` 등 문제 발생 가능 |

**[선택 이유]**

- 팀 내 경험 부족 → 좀 더 많은 자료가 필요
- 종속성 이슈, 일부 라이브러리 미지원
- 실무 최신 표준: Next.js 15.x (npm 다운로드 약 60% 이상, 공식 문서/템플릿 70% 이상 적용)
    - 오히려 바뀌지 않은 부분에 대한 자료는 적을 것이라 추론
    - 여전히 많이 쓰이는 버전: Next.js 14.x (특히 대규모/레거시/보수적 조직에서)
- Metadata API, loading.tsx, error.tsx 등 주요 기능 공식 안정 지원
- Webpack 기본 번들러
- SEO + SSR + 실시간 반응성 확보
    - 커뮤니티 서비스 특성
    - 조건부 렌더링이 많은 서비스 특성
    - 채팅, 알림과 같이 실시간 반응성이 중요한 서비스 특성
- 22개의 팀 중 유일하게 다크모드
    - 14.1 미만 버전은 사용하는 것이 비효율적

---

# 📌 상태 관리

| 카테고리 | 라이브러리 | 버전 | 설치 명령어 | TS 5.4 | Next 14.1 | React18 | 후보 라이브러리 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 전역 상태 | `zustand` | ^5.0.3 | `npm install zustand@^5.0.3` | ✅ | ✅ | ✅ | `redux-toolkit`, `recoil` |
| 서버 상태 | `@tanstack/react-query` | ^5.56.2 | `npm install @tanstack/react-query@^5.56.2` | ✅ | ✅ | ✅ | `swr` |
| 지역 상태 | `useState`, `useReducer` | 내장 | - | ✅ | ✅ | ✅ | `context API`, `jotai` |

### ▶️ 전역 상태 관리 : **zustand**

- 우리에게 필요한 상태 관리
    1. 로그인 상태
    2. 팔로우 상태
    3. 알림 상태
    4. 채팅 읽음 여부 및 접속 중인 채팅방
    
    → 다양한 컴포넌트에서 필요하지만 상태 객체의 구조 자체는 복잡하지 않음
    
- 상태관리를 사용하지 않을 경우
    - 매번 props를 넘기고 이벤트마나 별도 처리 필요

| 비교 | **zustand (선택)** | redux |
| --- | --- | --- |
| 코드량 | 상태별로 store 파일 하나 | 코드량이 비교적 많음 <br> slice → action → store 연결 → 컴포넌트 연결 등 최소 4개의 파일 작성 |
| 생산성 | 파일 하나만 작성해도 되기 때문에 코드 작성 시간 적음 <br> 컴포넌트에서 불러 쓰기 편함 <br> 예상 소요 시간 : 1일 | 복잡하지 않은 전역 상태 구조로 보았을 때 비효율적 <br> 컴포넌트에서 dispatch 함수를 써가며 복잡하게 연결해야 함 <br> 예상 소요 시간 : 2일 |
| 가독성 | 하나의 store 파일에서 상태와 로직을 한 번에 볼 수 있음 <br> → 유지보수성이 뛰어남 | 상태 관리 로직이 한 파일에 보이지 않고 분리돼있어 이동해 가며 봐야 함 | - 버전 <br> - React 18, Next.js 14.1, TypeScript 5.4와 호환

### ▶️ 서버 상태 관리 : **react-query**

- 서버 상태 관리는 비교적 복잡함
- swr은 단순 GET 기반 서버 상태 관리가 많을 때 주로 사용
- 우리 서비스는 댓글 등록, 좋아요 등록, 팔로우 알림, 채팅 전송, 받기와 같이 사용자간 CRUD 상호작용이 많음
- 버전
    - React 18, Next.js 14.1, TypeScript 5.4와 호환

### ▶️ 지역 상태 관리 : **useState, useReducer**

- 관리해야 할 지역 상태 변수를 수직적으로 많이 선언해야 할 때 : useReducer
- 간단하게 isLoading 정도만 관리할 때 : useState()
- 모달 켜고 끌 때 isOpen 정도 : useState()
    - 또는 전역으로 zustand로 관리할 수도 있음
    - 때문에 jotai까지 상태 관리를 위해 두 개의 라이브러리까지 필요하지 않음

---

# 📌 폼 & 유효성 검증

| 카테고리 | 라이브러리 | 버전 | 설치 명령어 | TS 5.4 | Next 14.1 | React18 | 후보 라이브러리 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 폼 핸들링 | `react-hook-form` | ^7.53.0 | `npm install react-hook-form@7.53.0` | ✅ | ✅ | ✅ | `formik` |
| 유효성 검증 | `zod` | ^3.23.8 | `npm install zod@3.23.8` | ✅ | ✅ | ✅ | `yup` |

### ▶️ 폼 핸들링 : **react-hook-form**

- 회원가입 때 필요
- 이메일, 비밀번호, 닉네임 등을 한 번에 제출하는 처리 로직 때 필요
- 라이브러리를 사용하지 않았을 때의 문제점
    
    
    | **문제점** | **설명** |
    | --- | --- |
    | 상태 변수 폭발 | `useState` 수십 개 생김 → 코드 가독성 하락 |
    |  | `onSubmit` 안에서 조건문 직접 처리 → 재사용 불가, 코드 중복 |
    | 에러 메시지 분리 어려움 | 어떤 필드에 어떤 에러가 있는지 관리 따로 해야 함 |
    | 사용자가 변경한 필드, 커서 아웃포커스 됐을 때 등 직접 관리해야 함 | 어떤 필드를 사용자가 수정했는지 추적 어려움 |
    | React 최적화 문제 | `setState`마다 리렌더 → 성능 이슈 발생 (모바일, textarea 등) |

### ▶️ 유효성 검사 : **zod**

- 유효성 체크할 때 필요
    - 회원가입, 로그인, 게시글 작성, 신고 등 서비스 내 다양한 제출 폼 존재
- 라이브러리를 사용하지 않았을 때
    
    ```jsx
    if (!email.includes('@') || password.length < 8) {
      alert('입력값이 잘못됐습니다');
    }
    ```
    
    - 직접 정규표현식을 작성
    - email인지 아닌지를 위한 조건문을 직접 작성
- 버전
    - React 18, Next.js 14.1, TypeScript 5.4와 호환
    - 비교적 최신인 3.23 이후 버전들에서 타입 호환성 문제와 회귀 문제들이 발견됨
        - https://github.com/colinhacks/zod/issues/3429
        - https://github.com/colinhacks/zod/issues/4027

---

# 📌 스타일링 & UI

| 카테고리 | 라이브러리 | 안정 버전 | 설치 명령어 | Next.js 14.1 | TS 5.4 | React 18 | 후보 라이브러리 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 스타일링 | `tailwindcss` | `^3.4.17` |  | ✅ | ✅ | ✅ | `styled-components`, `scss` |
| UI 컴포넌트 | `shadcn/ui` | `v2.3.0` | `npx shadcn@2.3.0 init` | ✅ | ✅ | ✅ | `chakra-ui`, `radix-ui` |
| 애니메이션 | `framer-motion` | `^11.13.1` | `npm install framer-motion@^11.13.1` | ✅ | ✅ | ✅ | `gsap` |
| 아이콘 | `lucide-react` | `^0.462.0` | `npm install lucide-react@0.462.0` | ✅ | ✅ | ✅ | `react-icons` |

### ▶️ 스타일 : **tailwindcss**

**일주일동안 Styled-components 설치 수**

![80a4741f-80a4-40db-be40-17f12e046857](https://github.com/user-attachments/assets/44b98d99-dd19-4d8c-b40d-8ab46bb6289e)

<img width="1624" alt="image 3" src="https://github.com/user-attachments/assets/325c3d07-b1d0-4f57-9039-ef1006329112" />

**일주일동안 tailwindcss 설치 수**

<img width="382" alt="image 4" src="https://github.com/user-attachments/assets/6bf629a1-8c20-490f-8d0d-86ac11d4ea4f" />

<img width="1624" alt="image 5" src="https://github.com/user-attachments/assets/93b36d71-8404-4f46-8ede-8e3b5eec70f5" />


### **결론**

두 라이브러리 설치 수는 약 3배 넘게 차이 남<br>
→ 확실히 tailwind가 트렌드<br>
→ 실무에서 tailwind 더 많이 사용되는 것으로 추론

**[tailwind]**

정적 class → 빠름<br>
다크모드 적용이 용이함<br>
(Lighthouse) performance : 99점

**[styled-components]**

런타임 스타일 생성 → 느림<br>
(Lighthouse) performance : 76점

### ▶️ UI 컴포넌트 : shadcn/ui

| 항목 | Chakra UI | Radix UI | **shadcn/ui** |
| --- | --- | --- | --- |
| 스타일 방식 | Emotion(CSS-in-JS) | 없음 (스타일 없음) | **Tailwind 기반** |
| 접근성 | ✅ ARIA 보장 | ✅ ARIA 보장 | ✅ radix 기반 → 자동 aria 처리 |
| 구성 방식 | 고정 props + config 기반 | headless → 사용자가 직접 구현 | ✅ **구현된 컴포넌트 + 커스터마이징 가능** |
| 디자인 일관성 | 테마 커스터마이징 필요 | 없음 | ✅ 기본 디자인 시스템 제공 |
| 학습 곡선 | 낮음 (설정 많음) | 높음 (직접 구현) | **낮음 (복붙 구조 + 수정 가능)** |
| SSR 대응 | 제한적 (Next App 구조 호환 불완전) | 가능 | ✅ App Router 100% 호환 |
| 퍼포먼스 | 느림 (Emotion 기반 리렌더 많음) | 빠름 | **빠름 (Tailwind + Static CSS)** |
| 우리 서비스 적합성 | ❌ 스타일 충돌, 디자인 통일 어려움 <br> tailwind를 못 쓰기 때문 <br> 호환 자체가 어려움 | ❌ 디자인 없음 → 직접 구성해야 시간적으로 비효율 | ✅ **기본 디자인 + 확장성 + SSR 완벽 <br> → 스타일과 마찬가지로 설치 수 차이가 많이 남** |

### ▶️ 애니메이션 : framer-motion

| 항목 | framer-motion | gsap |
| --- | --- | --- |
| **Next.js 호환성** | ✅ **React 기반**으로 완벽 호환
→ Server Component + Client Component 구분 가능 | ⚠️ DOM 기반 애니메이션
→ React 구조와 충돌 가능
(리액트가 아니라 DOM에 직접 접근해야 한다는 뜻) |
| **TS 지원** | ✅ 기본 제공 (자동 완성, 타입 안정성) | ❌ 공식 TS 지원 약함 (수동 타입 처리 필요) |
| **SSR/CSR 호환** | ✅ CSR은 물론 SSR 환경에서도 작동
→ 예: 모달, 탭, 슬라이드 초기 상태 처리 가능 | ❌ SSR에서 렌더링 타이밍 이슈 발생 가능
→ 라우터 전환 감지가 어려움 |
| **러닝커브** | ✅ props 기반 선언형 애니메이션
→ `initial`, `animate`, `exit` 정도만 알면 OK | ❌ imperative 방식, timeline 기반 로직 익숙해야 함
`exit` 같은 추상 개념이 없어 수동 언마운트해야 함 |
| **성능** | ✅ 대부분의 UI 애니메이션에서 충분한 성능
→ 리액트 앱 최적화에 적합 | ✅ 아주 정교한 고성능 애니메이션 가능 (게임 등) |
| **사용 사례** | ✅ 모달, 드롭다운, 페이지 전환 등 UI에 적합
→ 우리 서비스에 최적 | ✅ 복잡한 SVG, 스크롤 애니메이션 등에 최적 |
| **React 친화성** | ✅ React 의존 라이브러리 | ❌ React는 별도 연동이 필요함 |
| **파일 크기** | ✅ 상대적으로 가볍고 번들 영향 적음 | ❌ 상대적으로 무거움 |

**[선택 이유]**

- 우리 서비스는 모달 / 드롭다운 / 슬라이드 / 탭 / 전환 UI 애니메이션이 많음
- 앱 수준의 반응형 UI에 집중하는 구조
- React 기반 구조에서 SSR과 CSR 혼합 적용하고 있음
- SSR 구조에서도 안전한 작동 (Next.js 14.1 기준)
- `exit` 애니메이션을 통한 페이지 전환 부드럽게 처리 가능 (페이지 나갈 때 적용하는 애니메이션)
- 페이지별 전환, 알림 등장 등 UI의 **체감적 UX 향상**에 최적화

### ▶️ 아이콘 : lucide-react

- react-icons는 카테고리별로 지원하는 아이콘, 지원하지 않는 아이콘이 있음
    
    → 일관성을 해칠 수 있음
    
- 우리 서비스 특성 상 일관성 있는 몇 개의 아이콘을 여러 번 사용하는 것이 시각적으로 깔끔
- Tailwind 등과 매우 잘 어울림
    
    → className, strokeWidth를 쉽게 조정할 수 있음
    
- react-icons에 비해 가볍고 선명해서 반응형 UI에 적합
- 서비스 특성 상 github 아이콘이나 kakao 아이콘 같이 다른 기업의 아이콘이 필요하지 않음
    
    → react-icons를 사용할 이유가 없음
    

**react-icons**
<img width="377" alt="image 6" src="https://github.com/user-attachments/assets/aa05bd84-6b77-45a9-9bc9-d1db34c015ed" />

**lucide-react**
<img width="392" alt="image 7" src="https://github.com/user-attachments/assets/b40a468d-b0c5-4bf2-ae93-8c127dc94955" />

- 설치 수도 lucide-react가 더 많음
- 버전
    - `0.272.0` : Next.js 13/14, React 18, TypeScript 5.4와의 호환성이 검증된 마지막 안정 릴리즈 중 하나
    - 이후 버전(특히 0.300 이상) - 일부 프로젝트에서 Babel, Webpack, SWC 구성과 충돌 발생
    - 사용자/이슈 피드백 기준
        - `lucide-react@0.501.0` 기준 최근 GitHub 이슈
            - React Server Component 환경에서 svg strokeWidth 깨짐
            - vite + SSR 환경에서 icon preload 문제
            - tree-shaking 안 되는 사례 발생
    - 반면 `0.272.0`은 이미 많은 프로젝트에 실사용된 버전이라 문제 상황이 거의 0에 수렴

---

# 📌 인증 & 보안

| 세부 카테고리 | 라이브러리 | 버전 | 설치 명령어 | TS 5.4 | Next.js 14.1 | React 18 | 후보 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 쿠키 로그인 | `js-cookie` | ^3.0.5 | `npm install js-cookie` | ✅ | ✅ | ✅ | `universal-cookie` |
| JWT 처리 | `jose` | ^5.9.6 | `npm install jose` | ✅ | ✅ | ✅ | `jsonwebtoken` |
| 고유 ID 생성 | `uuid` | ^9.0.1 | `npm install uuid` | ✅ | ✅ | ✅ | `nanoid` |

### ▶️ 쿠키 로그인 : js-cookie

- `access_token`, `refresh_token`, `device_id`를 쿠키에 저장할 때 필요
- 이후 API 요청에서 꺼낼 때 필요
- uuid를 통해 디바이스 id를 함께 활용하면서 사용
- 버전
    - 2년 전 업데이트 이후 안정적으로 운영 중

### ▶️ jwt 처리 : jose

- 로그인 후 받은 `access_token`과 `refresh_token`을 검증하거나 디코딩할 때
- 서버 사이드 렌더링 시 토큰 유효성 검증할 때 사용
- `jsonwebtoken`보다 보안성이 높음
- 최신 Next.js + TS 환경과 잘 맞음

### ▶️ 고유 id 생성 uuid

- 로그인 시 device_id 생성 - uuid가 필요한 핵심 이유
- 채팅/댓글 등 Optimistic UI 렌더링에 필요한 임시 ID 생성

---

# 📌 네트워크 & 유틸

| 세부 카테고리 | 라이브러리 | 버전 | 설치 명령어 | TS 5.4 | Next.js 14.1 | React 18 | 후보 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| HTTP 요청 | `axios` | ^1.6.8 | `npm install axios@1.6.8` | ✅ | ✅ | ✅ | fetch API |
| 날짜 처리 | `date-fns` | ^4.1.0 | `npm install date-fns@4.1.0` | ✅ | ✅ | ✅ | `dayjs` |
| 커스텀 훅 유틸 | `react-use` | ^17.5.1 | `npm install react-use@17.5.1` | ✅ | ✅ | ✅ | 자체 커스텀 훅 구현 |
| 웹소켓 | `socket.io-client` | ^4.8.1 | `npm install socket.io-client@4.8.1` | ✅ | ✅ | ✅ | - |

### ▶️ HTTP 요청

- 사용 시점 / 상황
    - 게시글 목록 조회
    - 답글 CRUD
    - 게시글 CRUD
    - 로그인/ 회원가입 등
- fetch API
    - 체이닝 문제
    - 가독성 떨어짐
    - 반복되는 에러 처리 구문

### ▶️ 날짜 처리 : date-fns

- 상황
    - 게시글 업로드 후 전체 목록에서 보이는 업로드 시점
    - 게시글 상세 화면에서 보이는 업로드 시점
    - 채팅 시점
    - 알림 시점
    - 당일 자정이 지나지 않은 경우 오전/오후 h:m 형식으로 변환 필요
    - 자정이 지난 경우 yyyy년 m월 d일로 변환 필요 (채팅)
    - 자정이 지난 경우 yy년 m월 d일로 변환 필요(게시글/알림)
- dayjs와의 비교
    
    
    | 항목 | `date-fns` | `dayjs` |
    | --- | --- | --- |
    | **트리 셰이킹 (Tree Shaking)** | `import { format } from 'date-fns'` <br> → 필요한 기능만 import 가능 | 대부분 단일 “엔트리”에서 임포트 <br> → 모든 기능이 번들링됨 |
    | **번들 크기** | 작음 (5KB 이하) | 기본 코어만 8~10KB <br> plugin 사용 시 번들 크기 급격히 증가 |
    | **TypeScript 지원** | 타입 정의가 정확하고 친절 | 타입 지원 미비 / any 남발 |
    | **기능 확장성** | 날짜 비교, 시간 차이 계산, 달력 기능 등 많은 기능 내장 | 단순 포맷팅 중심 → 플러그인 설치 필요 ( → 번들 크기 증가) |
    | **SSR 호환성** | 잘 됨 | 일부 환경에서 문제 존재 (e.g. `window` 참조 등) |
    | **기능 예시** | `format`, `differenceInDays`, `addDays`, `isBefore`, `parseISO`, `formatDistanceToNow` 등 | `format`, `fromNow` 정도가 일반적 <br> → 나머진 플러그인 필요 |
    | **개발자 경험** | 코드 자동완성, 타입 안정성 보장 | TS 환경에서 any 자주 발생 (타입 안정성 X) |

### ▶️ 커스텀 훅 유틸 : react-use

| 기능 | 사용 상황 | react-use 없이 구현하면? | 결과 |
| --- | --- | --- | --- |
| **useToggle** | 알림 on/off, 다크모드 토글 등 on/off 전환 시 필요 | `useState`로 직접 boolean 반전 구현 | 로직 중복, 한두 번 이상 쓰면 번거로움 |
| **useLocalStorage** | localStorage와 상태 동기화 <br> → 자동 로그인 설정 저장 <br> → 마지막 테마 기억 등에 적용 | `localStorage.getItem/setItem` 수동 조작 + <br> `useEffect` 필요 | 코드 길어지고 버그 가능성 ↑ |
| **useDebounce** | 입력값의 변화를 지연시켜서 반응 <br> → 변화마다 api 호출 : 서버 부하가 큼 <br> 사용자가 멈췄을 때를 감지 | `setTimeout`, `clearTimeout` 로직 매번 작성해야 함 | 실수하기 쉬움, 재사용 어려움 |

### ▶️ 웹 소켓 : socket.io-client (채팅/알림)

- 없으면 채팅/알림 구현 자체가 불가능
- 채팅
    - 실시간 텍스트/사진 송수신
    - 채팅방 목록 최신순 즉시 정렬 / 전송 받은 메시지 즉시 업데이트
- 알림
    - 알림 왔을 경우 메인 페이지에 바로 표시
    - 누군가 팔로우/좋아요/댓글 시 즉시 실시간 알림 전송

---

# 📌 테스트

| 세부 카테고리 | 라이브러리 | 버전 | 설치 명령어 | TS 5.4 | Next.js 14.1 | 후보 |
| --- | --- | --- | --- | --- | --- | --- |
| 테스트 도구 | `vitest` | ^1.4.0 | `npm install -D vitest` | ✅ | ✅ | `jest` |
| React 테스트 | `@testing-library/react` | ^14.0.0 | `npm install -D @testing-library/react` | ✅ | ✅ | - |

### ▶️ 테스트 러너

- 단위 테스트와 통합 테스트를 빠르게 실행
- TypeScript 완벽 지원
- HMR 환경에서 vite 기반 번들러와 호환성 우수
- ES Module 기반으로 구성된 Next.js와 궁합 좋음
- 테스트 통과/실패 여부를 알려줌

| 항목 | vitest | jest |
| --- | --- | --- |
| 실행 속도 | 빠름 (ESM + Vite 기반) | 느림 (transpile 후 실행) <br> hmr 환경 테스트가 안 됨 |
| 설정 | 단순 (vite.config.ts 기반) | 복잡 (babel, ts-jest 등 필요) <br> babel 설정 오류 많이 남 |
| 모듈 호환성 | ESM 완전 호환 | CommonJS 기반, ESM 호환 어려움 |
| React 18/Next 14 호환 | ✅ | 일부 config에서 충돌 |
| TS 5.4 호환 | ✅ | ✅ |

→ @testing-library/react로 작성된 테스트 케이스를 실행하면서 “성공”/”실패”를 판별

### ▶️ UI 상호작용 테스트

- 사용 상황
    - 채팅창 입력 후 엔터 시 UI 반응 확인 등
    - 로그인 폼 유효성 테스트 (버튼 활성화 여부)
    - 회원가입 중 이메일 중복확인 버튼 테스트
    - 게시글 작성/수정 시 값이 잘 반영되는지 테스트 (작성 버튼 활성화 여부)
    - 마이페이지 폼 UI 동작 확인 / 조건부 렌더링 테스트
    - 버튼 클릭 시 UI 변화, 알림 뱃지, 토글 등 인터랙션 테스트
- 사용자 상호작용 중심의 테스트
- DOM 기반 테스트

→ 직접 개발 서버에서 테스트하기 어려운 상황을 코드에 수치/텍스트를 별도로 넣어 테스트

→ 테스트 케이스 작성에 가까운 테스트

---

# 📌 최종 사용 라이브러리 모음

### 🛠️ 메인 언어/라이브러리

| 카테고리 | 라이브러리 | 버전 | 설치 명령어 | TS 5.4 | Next 14.1 | React18 | 후보 라이브러리 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 프레임워크 | `next` | 14.1.4 | `npm install next@14.1.4` | ✅ | ✅ | ✅ | - |
| 런타임 | `react`, `react-dom` | 18.2.0 | `npm install react@18.2 react-dom@18.2` | ✅ | ✅ | ✅ | - |
| 타입 시스템 | `typescript` | 5.4.4 | `npm install typescript@5.4.4` | ✅ | ✅ | ✅ | - |
| 모듈 번들러 | `webpack` | 5.88.2 | 내장 | ✅ | ✅ | ✅ | `turbopack` (빌드 실험적) <br> → 개발 모드에서 빠른 개발을 위해서만 사용 |

### 🛠️ 상태 관리

| 카테고리 | 라이브러리 | 버전 | 설치 명령어 | TS 5.4 | Next 14.1 | React18 | 후보 라이브러리 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 전역 상태 | `zustand` | ^5.0.3 | `npm install zustand@^5.0.3` | ✅ | ✅ | ✅ | `redux-toolkit`, `recoil` |
| 서버 상태 | `@tanstack/react-query` | ^5.56.2 | `npm install @tanstack/react-query@^5.56.2` | ✅ | ✅ | ✅ | `swr` |
| 지역 상태 | `useState`, `useReducer` | 내장 | - | ✅ | ✅ | ✅ | `context API`, `jotai` |

### 🛠️ 폼 & 유효성 검증

| 카테고리 | 라이브러리 | 버전 | 설치 명령어 | TS 5.4 | Next 14.1 | React18 | 후보 라이브러리 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 폼 핸들링 | `react-hook-form` | ^7.53.0 | `npm install react-hook-form@7.53.0` | ✅ | ✅ | ✅ | `formik` |
| 유효성 검증 | `zod` | ^3.23.8 | `npm install zod@3.23.8` | ✅ | ✅ | ✅ | `yup` |

### 🛠️ 스타일링 & UI

| 카테고리 | 라이브러리 | 안정 버전 | 설치 명령어 | Next.js 14.1 | TS 5.4 | React 18 | 후보 라이브러리 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 스타일링 | `tailwindcss` | `^3.4.17` | `npm install -D tailwindcss postcss autoprefixer` | ✅ | ✅ | ✅ | `styled-components`, `scss` |
| UI 컴포넌트 | `shadcn/ui` | `v2.3.0` | `npx shadcn@2.3.0 init` | ✅ | ✅ | ✅ | `chakra-ui`, `radix-ui` |
| 애니메이션 | `framer-motion` | `^11.13.1` | `npm install framer-motion@^11.13.1` | ✅ | ✅ | ✅ | `gsap` |
| 아이콘 | `lucide-react` | `^0.462.0` | `npm install lucide-react@0.462.0` | ✅ | ✅ | ✅ | `react-icons` |

### 🛠️ 인증 & 보안

| 세부 카테고리 | 라이브러리 | 버전 | 설치 명령어 | TS 5.4 | Next.js 14.1 | React 18 | 후보 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 쿠키 로그인 | `js-cookie` | ^3.0.5 | `npm install js-cookie` | ✅ | ✅ | ✅ | `universal-cookie` |
| JWT 처리 | `jose` | ^5.9.6 | `npm install jose` | ✅ | ✅ | ✅ | `jsonwebtoken` |
| 고유 ID 생성 | `uuid` | ^9.0.1 | `npm install uuid` | ✅ | ✅ | ✅ | `nanoid` |

### 🛠️ 네트워크 & 유틸

| 세부 카테고리 | 라이브러리 | 버전 | 설치 명령어 | TS 5.4 | Next.js 14.1 | React 18 | 후보 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| HTTP 요청 | `axios` | ^1.6.8 | `npm install axios@1.6.8` | ✅ | ✅ | ✅ | fetch API |
| 날짜 처리 | `date-fns` | ^4.1.0 | `npm install date-fns@4.1.0` | ✅ | ✅ | ✅ | `dayjs` |
| 커스텀 훅 유틸 | `react-use` | ^17.5.1 | `npm install react-use@17.5.1` | ✅ | ✅ | ✅ | 자체 커스텀 훅 구현 |
| 웹소켓 | `socket.io-client` | ^4.8.1 | `npm install socket.io-client@4.8.1` | ✅ | ✅ | ✅ | - |

### 🛠️ 테스트

| 세부 카테고리 | 라이브러리 | 버전 | 설치 명령어 | TS 5.4 | Next.js 14.1 | React 18 | 후보 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 테스트 도구 | `vitest` | ^2.1.8 | `npm install -D vitest` | ✅ | ✅ | ✅ | `jest` |
| React 테스트 | `@testing-library/react` | ^14.3.1 | `npm install -D @testing-library/react` | ✅ | ✅ | ✅ | - |

---

# 💥 1차 피드백

- **turbopack이 빠른 이유**
    - https://nextjs.org/docs/app/api-reference/turbopack
    - next.js는 클라이언트, 서버를 포함하여 최소 두 개의 출력 환경이 존재한다. 이때 여러 컴파일러를 관리하고 번들을 연결하는 것이 비효율적이기 때문에 단일, 통합된 그래프를 사용한다.
    - 작은 규모의 프로젝트에서 번들링을 생략하고 네이티브 ESM에 의존하는 것이 효과적일 수 있지만 네트워크 요청이 많을 때, 대규모 프로젝트에서는 느려질 수 있다. 때문에 터보팩은 개발 모드에서 최적화된 방식으로 번들링을 수행한다.
        
        → 추가로, cacheTime을 설정하여 네트워크 요청 횟수를 줄일 수 있다.
        
        예를 들어, 새로 등록되는 게시글이 없지만 한 사용자가 지속적인 새로고침을 수행한다면 이는 과도한 네트워크 요청을 발생시킬 수 있다.
        
    - 위에 말한 캐시타임과 비슷한 맥락에서 Turbopack은 코어 간 작업을 병렬화하고 결과를 함수 수준까지 캐시한다. 완료 후, 터보팩은 이와 같은 작업을 반복하지 않는다.
    - 터보팩은 lazy 번들링을 통해 개발 서버에서 실제로 요청한 것만 번들링한다. 이를 통해 초기 컴파일 시간과 메모리 사용량을 줄일 수 있다.

→ 때문에 개발 모드에서는 터보팩을 사용하여 빠른 개발 속도를 가져가고자 한다.

# 💥 2차 피드백

### Lighthouse 용어 정리

https://developer.chrome.com/docs/lighthouse/performance/first-contentful-paint?hl=ko

**[FCP] 컨텐츠가 포함된 첫 페인트**

해당 페이지로 이동한 후, 브라우저가 첫 번째 DOM 콘텐츠를 렌더링하는 데 걸리는 시간

**[TBT] 총 차단 시간**

마우스 클릭, 화면 탭 또는 키보드 반응과 같은 사용자 입력에 페이지가 응답하지 못하는 총 시간

합계는 콘텐츠가 포함된 첫 페인트(FCP)와 상호작용 시간(TTI) 사이의 모든 차단되는 부분의 시간의 합

**[Speed Index] 속도 색인**

페이지 로드 중에 콘텐츠가 시각적으로 표시되는 속도

페이지가 로딩되는 중 연속적 프레임을 남겼을 때 언제 프레임에 콘텐츠가 보이기 시작하는가

**[LCP] 컨텐츠가 포함된 총 페인트**

가장 큰 콘텐츠 요소가 화면에 렌더링되는 시점

**[CLS] 누적 레이아웃 변경**

페이지 생존 시간동안 발생하는 모든 예상치 못한 레이아웃 변경에 대한 레이아웃 변경 점수 중 가장 큰 세션 시간

레이아웃 전환은 일반적으로 리소스가 비동기식으로 로드되거나 DOM 요소가 기존 콘텐츠보다 먼저 페이지에 동적으로 추가될 때 발생

### Next.js 14.2, 14.3 실험적인 부분 정리, 버전 조금 더 자세한 고민

- v15
    - 전반적으로 계속 업데이트가 되고 있기 때문에 아직 안정적이지 않다고 판단.
- v14.1
    - https://github.com/vercel/next.js/releases/tag/v14.1.4
    - This release is backporting bug fixes. It does **not** include all pending features/changes on canary.
    라는 문구로 보아 실험적인 것은 아직 반영되지 않은 버전이며 14.1.4 이후 14.1은 업데이트되지 않고 있음.
    - 그만큼 안정적이기 때문에 14.1의 업데이트는 완료된 것으로 판단
- v14.2
    - v14.2.28이 15일 전 업데이트인 만큼 아직 v14.2에 버그가 존재할 가능성이 있으며 앞으로도 14.2 버전이 업데이트될 가능성이 있어 안정적이지 않다고 판단.
- v14.3
    - https://www.npmjs.com/package/next?activeTab=versions
    - npm 버전 기록을 보았을 때 v14.3 은 아직 canary 버전들만 존재하며 안정적으로 출시된 버전이 존재하지 않음