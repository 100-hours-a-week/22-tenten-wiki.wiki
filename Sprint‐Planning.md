## 스프린트 작업일수

### 스프린트 플래닝

## 📅 스프린트 일정 요약표

| 이름                 | 날짜              | 작업일수 | 비고 |
|----------------------|-------------------|----------|------|
| 스프린트 1 플래닝     | 2025년 3월 31일    | 0.5      | 서비스 기획 |
| 스프린트 1           | -                 | 8        | 서비스 기획, 기술 검토 |
| 스프린트 1 리뷰 & 회고 | 2025년 4월 10일    | 0.5      | - |
| 스프린트 2 플래닝     | 2025년 4월 14일    | 0.5      | 설계 |
| 스프린트 2           | -                 | 9        | 설계 |
| 스프린트 2 리뷰 & 회고 | 2025년 4월 25일    | 0.5      | - |
| 스프린트 3 플래닝     | 2025년 4월 28일    | 0.5      | MVP 개발 |
| 스프린트 3           | -                 | 7        | MVP 개발 |
| 스프린트 3 리뷰 & 회고 | 2025년 5월 9일     | 0.5      | - |
| 스프린트 4 플래닝     | 2025년 5월 12일    | 0.5      | 1차 배포 및 출시 |
| 스프린트 4           | -                 | 9        | 홍보 및 유지보수 |
| 스프린트 4 리뷰 & 회고 | 2025년 5월 23일    | 0.5      | - |
| 스프린트 5 플래닝     | 2025년 5월 26일    | 0.5      | 유지보수 |
| 스프린트 5           | -                 | 8        | 유지보수 및 업데이트 개발 |
| 스프린트 5 리뷰 & 회고 | 2025년 6월 5일     | 0.5      | - |
| 스프린트 6 플래닝     | 2025년 6월 9일     | 0.5      | 업데이트 개발, 2차 배포 및 출시 |
| 스프린트 6           | -                 | 9        | 6월 16일 - 2차 업데이트 |
| 스프린트 6 리뷰 & 회고 | 2025년 6월 20일    | 0.5      | - |
| 스프린트 7 플래닝     | 2025년 6월 23일    | 0.5      | 유지보수 |
| 스프린트 7           | -                 | 9        | 유지보수 및 업데이트 개발 |
| 스프린트 7 리뷰 & 회고 | 2026년 7월 4일     | 0.5      | - |
| 스프린트 8 플래닝     | 2025년 7월 7일     | 0.5      | 3차 업데이트 |
| 스프린트 8           | -                 | 9        | 7월 7일 - 3차 업데이트, 유지보수, 업데이트 개발, 부하테스트 대회 |
| 스프린트 8 리뷰 & 회고 | 2025년 7월 18일    | 0.5      | - |
| 스프린트 9 플래닝     | 2025년 7월 21일    | 0.5      | 업데이트 개발 및 문서 총 정리 |
| 스프린트 9           | -                 | 9        | 7월 28일 - 4차 업데이트 |
| 스프린트 9 리뷰 & 회고 | 2025년 8월 1일     | 0.5      | - |

<br />

## 스프린트 플래닝 포커 카드 통합본

<h2 data-start="130" data-end="142" class="">🧩 스프린트 1</h2>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
우선순위 | 업무명 | 플래닝 포인트 | 담당자 | 이유
-- | -- | -- | -- | --
1 | [ALL] 서비스 기획 | 3.0 | daisy, rick, astra, dobby, hazel, marcello | 전체 기획 방향성과 핵심 기능 정의가 포함되어 가장 중요함 / 전체 서비스 구조와 방향을 먼저 잡아야 화면 설계 및 기능 정의가 가능함
2 | [ALL] 화면 설계서 | 3.0 | daisy, rick, astra, dobby, hazel, marcello | 개발 기준이 되는 핵심 문서로 우선 정의가 필요함 / 설계 이후 기능을 명확하게 정리하는 작업으로 중요함
3 | [ALL] 기능 정의서 | 2.5 | daisy, rick, astra, dobby, hazel, marcello | 기획/기능 정의 이후 시각화되어야 개발 흐름이 잡힘 / UX 흐름을 시각화하고 후속 기능 정의 기반
4 | [AI] 소셜봇 기술 검토 및 LLM 모델 탐색 | 1.5 | astra, dobby | 초기 모델 선정 실패 시 전체 기능이 변경될 위험 있음 / 인공지능 기능을 위한 기술 선행 검토는 필요하지만, 개발보다 전 단계로 상대적 우선순위는 중간

</div></div>

<h2 data-start="798" data-end="810" class="">🧩 스프린트 2</h2>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
우선순위 | 업무명 | 플래닝 포인트 | 담당자 | 이유
-- | -- | -- | -- | --
1 | [FULL] erd 설계 | 2.0 | daisy, rick | DB 구조는 모든 기능의 토대 / 데이터 구조가 모든 기능 구현의 기반이므로 중요함 / 빠르게 착수해야 함
2 | [FULL] api 명세서 작성 | 2.0 | daisy, rick | 프론트와 백엔드 협업을 위한 핵심 명세 문서 / 통신 규약 수립 필요 / ERD 기반 병행 가능
3 | [FULL] 클래스/시퀀스 다이어그램 작성 | 1.0 | daisy, rick | 시스템 흐름 시각화를 위한 문서화 작업 / API 명세 후 작성
4 | [CLOUD] 클라우드 아키텍쳐 설계 및 비용 산정(1~4차 배포) | 1.0 | hazel, marcello | 배포 전략 수립을 위한 필수 설계 / 운영 리스크 감소 / 병렬
5 | [AI] 양자화된 LoRA 모듈 탐색 및 데이터 품질 검토 (QLoRA 기반) | 1.0 | astra, dobby | 경량화 기술 검토 / 사전 조사 중심 / 모델 적용성 탐색
6 | [AI] 텍스트 콘텐츠 요약 기능 계획 | 1.0 | astra, dobby | 요약 로직 정의 필요 / 긴급도는 낮음 / 빠르게 기획 완료
7 | [AI] 소셜봇 페르소나 기획 (성격, 말투) | 1.0 | astra, dobby | 초기 기획 작업으로 페르소나 설계 기반 / 몰입도 및 자연스러움 확보
8 | [AI] LLM으로 캐릭터별 대화 데이터셋 생성 (~400쌍) | 1.0 | astra, dobby | 이후 파인튜닝을 위한 주요 리소스 / 사전 데이터 구축

</div></div>

<h2 data-start="1701" data-end="1713" class="">🧩 스프린트 3</h2>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
우선순위 | 업무명 | 플래닝 포인트 | 담당자 | 이유
-- | -- | -- | -- | --
1 | [FULL] 게시글 CRUD 구현 | 2.0 | daisy, rick | SNS 서비스의 주 기능이며, 이후 좋아요, 댓글 등과 연결됨 / 사용자 랜딩 페이지 제공
2 | [FULL] 회원가입/로그인 구현 (OAUTH 포함?) | 1.0 | daisy, rick | 서비스 기본 진입 구조이자 보안 요소 포함 / 모든 사용자 인증 기반 기능의 핵심
3 | [CLOUD] 클라우드 빅뱅 배포 | 2.0 | hazel, marcello | 기능이 쌓이기 전에 배포 체계 확보 필요 / 실 배포 환경 통합 테스트
4 | [AI] LoRA 파인튜닝 및 성능 평가 | 2.0 | astra, dobby | 모델 성능 향상 작업 / 데이터셋이 준비된 이후 실험
5 | [AI] Whisper를 통한 자막 생성 기능 구축 | 1.0 | astra, dobby | 영상 요약 기능 기반 / 모델 준비 시 빠르게 프로토타입
6 | [FULL] 좋아요 구현 | 1.0 | daisy, rick | SNS 상호작용에 필요한 서브 기능 / CRUD 기반 완료 후
7 | [AI]  STT 성능 및 다국어 대응 논의 | 1.0 | astra, dobby | 글로벌 대응성 검토용 / 기술 도입 여부 및 전략 논의

</div></div>

<h2 data-start="49" data-end="61" class="">🧩 스프린트 4</h2>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
우선순위 | 업무명 | 플래닝 포인트 | 담당자 | 이유
-- | -- | -- | -- | --
1 | [AI] LLM + LoRA 구조로 서빙 구현 (FastAPI + GPU 인스턴스) | 2 | astra, dobby | 실제 AI 서비스 서빙 구조 / GPU + FastAPI 구조
2 | [FULL] 마이페이지 조회 및 수정 구현 | 1.5 | daisy, rick | 사용자 중심 기능 마무리 단계 / 개인정보 확인 및 변경
3 | [FULL] 팔로우/팔로잉 구현 | 1.5 | daisy, rick | SNS 구조 강화 필수
4 | [FE] next.js 마이그레이션 및 재설계 | 1.5 | daisy | 프론트 구조 리팩토링 / SEO 및 유지보수성 향상
5 | [CLOUD] 클라우드 도커 콘솔 기반 배포 | 1.5 | hazel, marcello | 2차 배포 준비 / 운영 편의성 확보
6 | [AI] LangChain & LLM 기반 요약 기획 | 1 | astra, dobby | LLM 파이프라인 기획 / 후속 스프린트와 연계
7 | [AI] 게시물 작성/댓글 빈도, 업데이트 주기 등 ‘봇 활동 정책’ 설계 | 0.5 | astra, dobby | 자동화된 반응 제어 기준 수립 / 후속 개발 부담 경감

</div></div>

<h2 data-start="767" data-end="779" class="">🧩 스프린트 5</h2>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
우선순위 | 업무명 | 플래닝 포인트 | 담당자 | 이유
-- | -- | -- | -- | --
1 | [FULL] 알람 트리거 로직 및 알람 모델 구현 | 2.5 | daisy, rick | 실시간 알림 UX 고도화 / 사용자 피드백 시스템 핵심
2 | [ALL] 버그 수정 및 정책 보완 | 2 | daisy, rick, astra, dobby, hazel, marcello | 릴리즈 이후 오류 및 정책 강화 대응 / 전체 서비스 품질 핵심
3 | [CLOUD] 클라우드 도커 테라폼 기반 배포 | 2 | hazel, marcello | IaC 기반 자동화 / 운영 신뢰성과 반복 배포 확보
4 | [AI] 소셜봇 서비스 안정화(봇의 반응 로그 수집 및 시각화) | 2 | astra, dobby | 봇 품질 및 반응성 개선 위한 핵심 운영 피드백 루프
5 | [AI] 프롬프트 최적화 및 요약 스타일 논의 | 1.5 | astra, dobby | 실사용에 최적화된 ai 품질 개선 / 데이터 기반 튜닝

</div></div>


<h2 data-start="1353" data-end="1365" class="">🧩 스프린트 6</h2>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
우선순위 | 업무명 | 플래닝 포인트 | 담당자 | 이유
-- | -- | -- | -- | --
1 | [FULL] 채팅 구현 | 3 | daisy, rick | 실시간 상호작용 핵심 기능 / 실시간 통신 기반 구현 필요 / 프론트-백 소켓 연동
2 | [AI] Multi-bot 구조 구현 (분기 처리) | 2 | astra, dobby | 다양한 페르소나 분기 및 대화 흐름 제어 구조 설계
3 | [CLOUD] 클라우드 보안, 모니터링 서비스 구축 | 2 | hazel, marcello | 운영 환경 보안 및 실시간 리소스 상태 확인
4 | [AI] 소셜봇 추가 (LoRA 추가 학습) | 1 | astra, dobby | 기존 구조 확장 / 추가 fine-tune 적용 / 캐릭터 확장
5 | [AI] 텍스트/영상 요약 통합 로직 기획 | 1 | astra, dobby | 멀티모달 대응 위한 로직 통합 설계 / 콘텐츠 요약 기반 마련
6 | [AI] 유저 피드백 반영 | 1 | astra, dobby | 사용자 의견 반영 기반 기능 개선 / 서비스 만족도 향상

</div></div>

<h2 data-start="1979" data-end="1991" class="">🧩 스프린트 7</h2>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
우선순위 | 업무명 | 플래닝 포인트 | 담당자 | 이유
-- | -- | -- | -- | --
1 | [AI] 소셜봇과의 인터랙션 로직 개선 및 최적화 | 2 | astra, dobby | 사용자-봇 상호작용 자연스러움 개선 / 대화 흐름 최적화 / LLM UX 완성도 확보
2 | [CLOUD] 클라우드 k8s 구축 준비 | 2 | hazel, marcello | 배포 확장 준비 / 쿠버네티스 전환 사전 작업 / 도커 기반 구조 고도화
3 | [FULL] 깃허브 랭킹 구현 | 2 | daisy, rick | 외부 API 및 정렬 로직 구현 / 유저 활동 시각화 기능 / 협업 유도
4 | [AI] 자막 없음, 링크 비정상 등 오류 처리 추가 | 2 | astra, dobby | 영상 요약 기능의 예외 케이스 처리 / 사용자 경험 향상
5 | [AI] 소셜봇 응답 다양화 실험 및 안정성 평가 | 2 | astra, dobby | 반복 대화 방지 / UX 향상 / 소셜봇 인터랙션 개선

</div></div>

<h2 data-start="2556" data-end="2568" class="">🧩 스프린트 8</h2>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
우선순위 | 업무명 | 플래닝 포인트 | 담당자 | 이유
-- | -- | -- | -- | --
1 | [ALL] 부하테스트 대응 로직 구현 | 3 | daisy, rick, astra, dobby, hazel, marcello | 실 사용자 시뮬레이션을 통해 시스템 안정성 확보 / 운영 에러 방지 위한 마지노선
2 | [CLOUD] 클라우드 k8s 구축 | 3 | hazel, marcello | 전체 서비스 확장성과 배포 자동화 위한 핵심 인프라 작업 / 클라우드 인프라 완성
3 | [BE] 전체 API 쿼리 최적화 | 1.5 | rick | 성능 병목 해결 / 사용자 경험 개선 / 대규모 사용자 유입 대비
4 | [AI] 요약 텍스트 하이라이트/토글 기능 개발 | 1.5 | astra, dobby | 요약 결과 UX 향상 / 결과 가독성과 피드백 기능 강화
5 | [FE] 이벤트, css 향상 | 1 | daisy | UX 디테일 향상 / 전체 프론트 마감 퀄리티 강화

</div></div>


<h2 data-start="3128" data-end="3140" class="">🧩 스프린트 9</h2>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
우선순위 | 업무명 | 플래닝 포인트 | 담당자 | 이유
-- | -- | -- | -- | --
1 | [ALL] 전체 기능 통합 및 최종 점검 | 3 | daisy, rick, astra, dobby, hazel, marcello | 서비스 완성 전 모든 기능의 정합성 확인 / 실제 디스콰이엇 업로드 전 통합 QA
2 | [ALL] 리팩토링 | 3 | daisy, rick, astra, dobby, hazel, marcello | 코드의 가독성, 재사용성, 유지보수성을 높이는 구조적 정비 / 핵심 아키텍처 안정화
3 | [ALL] 문서화 및 오픈소스 가능성 논의 | 2 | daisy, rick, astra, dobby, hazel, marcello | 외부 공유 및 생태계 참여 여부 판단 / 대외 발표 및 전략 구상 포함
4 | [ALL] 전체 인프라 문서정리 및 유지보수 | 2 | daisy, rick, astra, dobby, hazel, marcello | 운영/이관/기술 공유에 필수

</div></div>


<br>

## 스프린트 플래닝 팀원별 포커카드
