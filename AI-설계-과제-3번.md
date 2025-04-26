# 단계 3: 서비스 아키텍처 모듈

## 1. 모듈화 적용 후 서비스 아키텍처 다이어그램 및 모듈 간 인터페이스 설계 내용
### overview
![Image](https://github.com/user-attachments/assets/c19b35ad-b8ee-4366-b771-ad38ebba15c9)

### module 1 : 유투브 요약
<p align="center"><img width="1000" alt="Image" src="https://github.com/user-attachments/assets/132f1c3f-7d32-4f7b-a941-410937cd315a" /></p>

### module 2 : 소셜봇
<p align="center"><img width="1000" alt="Image" src="https://github.com/user-attachments/assets/33829dd8-b5d0-435d-bd42-edaaa656c6c2" /></p>

## 2. 각 모듈의 책임과 기능
### 1) API 게이트웨이 (FastAPI Router)

- **책임**
    - 외부 요청 수신·인증·인가
    - 요청을 각 서비스 모듈로 분기
    - 공통 에러 포맷(400/500) 적용
- **기능**
    - `POST /api/v1/summaries` → YouTube 요약 모듈
    - `POST /api/v1/bot/roro/posts` → 소셜봇 게시물 생성
    - `POST /api/v1/bot/roro/comments` → 소셜봇 대댓글 생성
    - `POST /api/v1/bot/roro/chats` → 소셜봇 채팅 응답

### 2) YouTube 요약 모듈

1. **ValidateURL**
    - YouTube URL 포맷·도메인 검사
    - 실패 시 → `400 Bad Request`
2. **ExtractVideoID**
    - URL에서 `videoId` 파싱
3. **ExtractTranscript**
    - YouTube Data API / 자막 스크래핑으로 대본(Transcript) 추출
    - 실패 시 → `400 Bad Request`
4. **GenerateSummary**
    - LLM 호출 및 출력 생성
    - 입력: Transcript + 요약 프롬프트
    - 실패 시 → `500 Internal Server Error`
5. **ValidateSummary**
    - 생성된 요약 길이·포맷 검사
      - 검증 불통 시 GeneratSummary 호출
    - 실패 시 → `500 Internal Server Error`
6. **Response Formatter**
    - 최종응답 성공 시 → `201 {"message": "success", "data": {…}}`

### 3) 소셜봇 모듈

1. **PreProcessor**
    - 게시물·댓글·채팅 텍스트 정제
        - 비속어 필터링, 이모지·특수문자 제거
    - 실패 시 → `400 Bad Request`
2. **PersonaLoader**
    - DB(또는 설정 파일)에서 소셜봇 페르소나(톤·말투·정보) 로드
3. **PromptBuilder**
    - 템플릿(`prompt_template`) + 문맥(최근 게시물, 댓글, 채팅) + 페르소나 결합
    - 결과: LLM에 넘길 최종 프롬프트 문자열
4. **GenerateResponse (LLM Caller)**
    - LLM으로 출력 생성
    - 파라미터: `model`, `max_tokens`, `temperature` 등
    - 실패 시 → `500 Internal Server Error`
5. **PostProcessor**
    - LLM 출력 후처리
        - 불필요 공백·특수문자 정리
        - 길이 제한, 마크다운·이모지 적용
    - 최종 응답 성공 시 → `201 {"message": "success", "data": {…}}`

## 3. 모듈화로 기대되는 효과
1. **유지보수성 향상**
    - 각 모듈이 독립적으로 책임을 갖기 때문에, 특정 기능(예: 요약 로직, 소셜봇 응답 생성) 변경 시 전체 시스템에 미치는 영향 최소화
    - 오류 발생 시 원인 추적이 쉽고, 수정 범위를 좁혀 빠르게 대응 가능
2. **개발 생산성 증대**
    - 모듈별로 명확한 인터페이스(API 계약)가 정의되어 있어, 여러 팀원이 동시에 병렬 개발·테스트 가능
    - 새로운 기능이나 모델을 추가할 때, 기존 모듈과 충돌 없이 별도 브랜치·테스트로 작업
3. **확장성 확보**
    - LLM 교체·업그레이드, YouTube 요약 외 타 서비스(예: 기사 요약, 번역) 연동 등을 모듈 단위로 확장
    - 메시지 큐(RabbitMQ/Kafka)나 캐시(Redis) 같은 인프라 컴포넌트 도입도 부분 도입 후 전환 용이
4. **테스트 용이성**
    - 단위 테스트(Unit Test)·통합 테스트(Integration Test)를 모듈 단위로 설계 가능
    - 예: Validator만 모킹(mocking)해도 PromptBuilder 로직 검증, LLM 호출 없이 GenerateResponse 기능 테스트
5. **안정성 및 장애 격리**
    - 한 모듈에서 장애가 발생해도, API 게이트웨이 수준에서 적절한 오류 코드(400/500)로 핸들링 후 서비스 전체 장애로 확산 방지
    - 예: YouTube 모듈 오류 시 소셜봇 모듈은 계속 정상 동작
6. **재사용성(Reusability)**
    - 공통 Validator, PostProcessor, 로깅·모니터링 컴포넌트를 여러 서비스(요약·소셜봇·타 기능)에서 재활용
    - 새로운 API 엔드포인트 추가 시, 이미 구현된 모듈을 조합만 하면 빠르게 기능 구현
7. **운영·모니터링 효율화**
    - 모듈별 메트릭(요청량·응답시간·오류율)을 분리 수집 가능
    - 장애 구간 식별 후 특정 모듈만 스케일 아웃/인, 핫픽스 배포 등 집중 운영