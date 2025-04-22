## 단계 3: 서비스 아키텍처 모듈

### 1. 모듈화 적용 후 서비스 아키텍처 다이어그램 및 모듈 간 인터페이스 설계 내용
#### overview
![Image](https://github.com/user-attachments/assets/73051e25-c761-49d0-afd1-38cc02dc8aa8)

#### module 1 : 유투브 요약
<p align="center"><img width="1000" alt="Image" src="https://github.com/user-attachments/assets/132f1c3f-7d32-4f7b-a941-410937cd315a" /></p>

#### module 2 : 소셜봇
<p align="center"><img width="1000" alt="Image" src="https://github.com/user-attachments/assets/c838bcd4-6216-4cca-803d-f9027a5e7832" /></p>

### 2. 각 모듈의 책임과 기능
#### 1) API 게이트웨이 (FastAPI Router)

- **책임**
    - 외부 요청 수신·인증·인가
    - 요청을 각 서비스 모듈로 분기
    - 공통 에러 포맷(400/500) 적용
- **기능**
    - `POST /api/v1/summaries` → YouTube 요약 모듈
    - `POST /api/v1/bot/roro/posts` → 소셜봇 게시물 생성
    - `POST /api/v1/bot/roro/comments` → 소셜봇 대댓글 생성
    - `POST /api/v1/bot/roro/chats` → 소셜봇 채팅 응답

---

#### 2) YouTube 요약 모듈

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
    - 실패 시 → `400 Bad Request`
6. **Response Formatter**
    - 최종응답 성공 시 → `201 {"message": "success", "data": {…}}`

---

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

### 3. 모듈화로 기대되는 효과
