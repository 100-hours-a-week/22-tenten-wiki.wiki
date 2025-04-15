# AI 모델 서비스 설계 문서

## 단계 1: 모델 API 설계

### 1. API 엔드포인트 목록과 기능 설명
AI 서버는 `/api/v1/summarize`, `/api/bot/roro/posts`, `/api/bot/roro/mentions`, `/api/bot/roro/chats` 이렇게 네 가지의 엔드포인트를 제공한다.

- `/api/v1/summarize` 는 유투브 영상 링크를 입력받아 해당 유투브 동영상을 요약해주는 기능이다.
- `/api/bot/roro/posts`
- `/api/bot/roro/mentions`
- `/api/bot/roro/chats`

### 2. API의 입력과 출력 형식 명세
API는 JSON 형태의 POST 요청을 통해 입력을 받고, JSON 형식의 응답을 반환한다.

`/api/v1/summarize` 예시

입력

    {
    "url": "https://www.youtube.com/watch?v=VIDEO_ID"
    }

출력

    {
        message="success",
        data={
            "summary": summary,
            "video_id": video_id,
            "confidence": 0.95
             },
        processing_time=processing_time
    }


### 3. 서비스 전체 구조에서의 역할과 연동 관계
AI 서버는 백엔드로부터 REST API를 통해 요청을 받아, 각각의 기능을 수행한다.

- `/api/v1/summarize` 는 유저가 게시글 작성 시 호출되며 게시글 요약 기능을 제공한다.
- `/api/bot/roro/posts`
- `/api/bot/roro/mentions`
- `/api/bot/roro/chats`

### 4. API 호출/응답 예시
`/api/v1/summarize` 호출 시 입력 예시

    {
      "url": "https://www.youtube.com/watch?v=fnCY6ysVkAg"
    }

응답 예시

    {
      "message": "success",
      "data": {
        "summary": "• 서울대 교수회가 중고교 통합과 수능 중복 응시 등 교육 개혁안을 제시했습니다.\n• 초등 6년 과정은 소양 교육에, 중등 6년 과정은 기초 교육과 적성 탐색에 중점 
    을 둬야 한다는 의견이 있습니다.\n• 교육 체계의 근본적 재구조화가 필요하며, 이를 위해 정부와 국민의 협력이 중요하다고 강조했습니다。",
        "video_id": "fnCY6ysVkAg",
        "confidence": 0.95
      },
      "processing_time": 36.64
    }
   

## 단계 2: 모델 추론 성능 최적화

### 1. 기존 모델 추론의 성능 지표
모델 선택: `QWEN2.5/7b`
- 답변 정확성 
  - ✅ 프롬포트의 출력 형식을 지켰는가?
  - ✅ 단순 유투브 자막 나열이 아닌 핵심 내용을 요약하였는가?
- 답변 지연성
  - ❌ 1분 길이의 유투브 동영상 요약하는 데 걸린 시간: 40s
### 2. 식별된 성능 병목 요소와 분석 내용

### 3. 최적화 기법의 구체적인 계획
### 4. 최적화 적용 후의 기대 성능

## 단계 3: 서비스 아키텍처 모듈

### 1. 모듈화 적용 후 새롭게 설계된 서비스 아키텍처 다이어그램
### 2. 각 모듈의 책임과 기능
### 3. 모듈 간 인터페이스 설계 내용
### 4. 모듈화로 기대되는 효과
### 5. 모듈화된 설계가 텐텐의 서비스에 부합하는 근거
