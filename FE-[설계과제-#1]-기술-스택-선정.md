# 📌 사전 고려 사항

### **1. 우리 서비스, Kakaobase의 기능과 특징을 기준으로 보았을 때 가장 적합한 도구인가?**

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

### **2. 새로운 도구 사용에 있어 러닝 커브를 극복하며 도전할 것인가? 또는 개발 속도를 고려하여 익숙함을 선택할 것인가?**

**[결정]**

새로운 도구 사용 도전

**[근거]**

FE 시장이 빠르게 변하는 만큼 트렌드를 파악하고 공부하여 개발자로서의 성장을 도모하기 위함.

### **3. 서비스 자체 성능, 속도 측면에서 최선의 도구는 무엇인가?**

---

<h1>📌 언어</h1>
<h3>사전 자료조사 (선택지 비교)</h3>

종류 | 장점/특징 | 단점 | 개인적 이슈
-- | -- | -- | --
Javascript | 타입 미지정에 따른 코드 유연성 <br> 빠른 개발 속도 <br> 인터프리터 언어 <br> 비교적 높은 점유율 (JetBrain2022 기준 65%) <br> 광범위한 생태계 | 컴파일 시점에 타입 에러 확인 불가능 <br> 인터페이스 구현 불가능 → 공통 타입 설계가 비교적 어려움<br> 비교적 어려운 유지보수성 (잠재적 버그, 코드 복잡성) | 익숙함 |   |  
Typescript | Javascript 호환 가능컴파일 시점에 에러 확인 가능 <br> → 손쉬운 디버깅 <br> → 모든 JS 버그의 15%가 사전에 TS로 감지 가능  <br> 인터페이스 구현 가능  <br> 좋은 IDE 결합성  <br> VScode 툴 내부 : TS로 작성 <br> → TS 개발에 최적 <br> → 개발 생산성 향상기대되는 코드 입력 (자동완성) 지원 <br> 급성장 중인 생태계 | JS에 비해 비교적 러닝커브가 크게 존재 <br> 타입 지정에 따른 코드 생산성 하락 가능성 <br> 비교적 낮은 점유율 (JetBrain2022 기준 34%) <br> 비교적 복잡한 설정 | 새로운 도전

<h3>결론</h3>
개발 생산성, 유지보수성, 안전성에 있어 Typescript가 우위에 있음
<h3>결정적인 Typescript 선정 이유</h3>
<ul>
<li>알림 타입, 채팅 데이터 등 실시간 데이터 패칭이 빈번한 서비스 → 필수적
<ul>
<li>왜?</li>
<li>“모든 JS 버그의 15%가 사전에 TS로 감지 가능”이라는 특징을 최대한 응용해야 함</li>
<li>개발자가 개발 시 발견하지 못한 오류를 런타임 중 발생하게 되면 사용자에게 오류를 보여주게 되면서 ux 하락</li>
<li>[대표 예시] <a href="https://slack.engineering/typescript-at-slack/?utm_source=chatgpt.com">https://slack.engineering/typescript-at-slack/?utm_source=chatgpt.com</a>
<ul>
<li>실시간 채팅, 알림, 유저 기반 서비스, 조건부 컴포넌트 등 유사한 부분이 많음</li>
</ul>
</li>
</ul>
</li>
<li>마이페이지 같이 복잡한 조건부 컴포넌트가 있는 서비스
<ul>
<li>왜?</li>
<li>복잡한 조건부가 존재하는 컴포넌트에서 특히 개발자가 모든 예외를 생각하기 쉽지 않음</li>
<li>런타임에서 JS에선 undefined, null, 오타, 불완전한 응답 등으로 UI가 깨지기 쉽고
TS는 그걸 미리 강제하고, 자동 완성/추론/안정성까지 제공해서 유지보수까지 비교적 수월하게 가능.</li>
<li>기획 단계에서 많은 예외 케이스를 작성해 두었지만 혹시 모를 가능성 대비가 필요</li>
</ul>
</li>
<li>작지 않은 서비스 규모 / 짧지 않은 개발 기간 → 유지보수 중요
<ul>
<li>왜?</li>
<li>JS는 리팩토링 과정에서 예상치 못하게 발생하는 오류를 자동감지하지 않음</li>
<li>리팩토링/유지보수 과정에서 필수적</li>
</ul>
</li>
</ul>
<h3>버전 선정 이유</h3>
<ul>
<li>5.8</li>
</ul>

---

# 📌 프레임워크

### 사전 자료 조사 (선택지 비교)

| 종류 | 장점/특징 | 단점 | 개인적 이슈 |
| --- | --- | --- | --- |
| **Next.js** | 기본적으로 ts를 지원 <br> ssr 빠른 성능 <br> → SEO에 유리, 더 빠른 성능, 속도 |  | 새로운 도전 |
| React | 컴포넌트 기반 구조 <br> SPA | JS 라이브러리 - TS를 선택했기 때문 | 익숙함 |
| Vue.js | 컴포넌트 기반 구조 <br> SPA |  | 한 번 해봤지만 기억이 안 남 |
| VanillaJS |  | 프레임워크에서 지원해 주는 기능들을 직접 구현해야 함 → 온전한 서비스 개발에 집중하기 어려움 | 안 하고 싶음 |
| Svelte |  |  |  |

[출처1] https://kaestro.github.io/%EA%B0%9C%EB%B0%9C%EC%9D%B4%EC%95%BC%EA%B8%B0/2024/05/19/blog-migration-selection.html
https://www.erdcloud.com/d/FN49p8pDBmZTZjC9b


**버전별 특징**

| 종류 | 장점 | 단점 | 개인적 이슈 |
| --- | --- | --- | --- |
| **v15** |  |  | - |
| v14 |  |  | - |
| v13 이전 |  |  | - |

### Next.js v.15

- 채팅/ 알림/ 조건부 렌더링
- 사용자 개인 기반 커뮤니티가 주 기능인 서비스 특성상 초반 사용자 유입과 사용자 리텐션이 중요함
- 성능과 사용자 리텐션은 비례함
- 특히 실시간 기능이 있는 채팅에서 더더욱 성능은 중요함
- 빠른 성능이 필요함 → 아래 실질적 수치 비교 글 정리

내가 좋아요 누른 게시글 목록, 깃허브 기반 랭킹, 마이페이지 등 API 통신이 필요한 컴포넌트

- 사용자에게 페이지를 제공해 줄 때 완전히 만들어진 페이지를 제공함으로써 더 좋은 UX
- 비교적으로 확실하게 더 좋은 성능을 제공
- 채팅, 알림과 같이 실시간 데이터 fetch가 중요함
    - 더 빠름
- https://theodorusclarence.com/blog/nextjs-fetch-method?utm_source=chatgpt.com - [**[CSR vs SSR](https://theodorusclarence.com/blog/nextjs-fetch-method?utm_source=chatgpt.com#csr-vs-ssr)**](https://theodorusclarence.com/blog/nextjs-fetch-method?utm_source=chatgpt.com#csr-vs-ssr)
    - “로딩중”을 사용자에게 보여주는 것이 ux 측면에서 좋지 않으며 속도도 조금 더 느린 점 확인 가능
- https://blog.logrocket.com/create-react-app-vs-next-js-performance-differences/?utm_source=chatgpt.com

    - 실제 걸리는 초에서도 성능 차이가 발생함
    - 인스타그램과 유사한 커뮤니티 특성 상 사용자 리텐션이 중요함
        - 성능은 사용자 리텐션과 연관이 있음
        - https://huckabuy.com/20-important-page-speed-bounce-rate-and-conversion-rate-statistics/?utm_source=chatgpt.com - 증거 자료
    - 
- 단점
    - 러닝 커브 존재 → 극복 가능 요소

→ 다른 서비스에서는 필요 없나요?

---

# 2차 프레임워크 정리

<img width="1112" alt="image" src="https://github.com/user-attachments/assets/0d4a07c5-491f-4aa6-9117-15e6671a1d63" />

[SEO 출처1] https://homebody-coder.tistory.com/entry/React%EC%9D%98-SEO-%EC%B5%9C%EC%A0%81%ED%99%94-%EB%B0%A9%EB%B2%95-React-Helmet-Async-Prerender

