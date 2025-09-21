# 커뮤니티 서비스의 MCP(Model Context Protocol) 통합 가이드
## MCP 활용 시 시퀀스 다이어그램
### 모듈 1 (유투브 요약)
```mermaid
sequenceDiagram
    participant User as 사용자
    participant Host as MCP Host
    participant AI as AI 모델
    participant Client as MCP Client
    participant Server as YouTube MCP Server
    participant Functions as 유튜브 자막 함수
    
    User->>Host: "유튜브 링크"
    Host->>AI: 유투브 링크 전달
    AI->>AI: 유튜브 링크 인식
    AI->>Host: 사용 가능한 도구 요청
    Host->>Client: 도구 목록 요청
    Client->>Server: 도구 정보 요청
    Server->>Client: 도구 목록 및 메타데이터 반환
    Client->>Host: 도구 정보 전달
    Host->>AI: 도구 정보 제공
    AI->>AI: get_transcripts 함수 선택 및 파라미터 추출
    AI->>Host: get_transcripts(URL) 호출 요청
    Host->>Client: 도구 호출 요청
    Client->>Server: get_transcripts(URL) 함수 호출
    Server->>Functions: 함수 실행
    Functions->>Server: "유튜브 자막 텍스트" 결과 반환
    Server->>Client: 결과 반환
    Client->>Host: 결과 전달
    Host->>AI: 도구 실행 결과 제공
    AI->>AI: 요약문 생성
    AI->>Host: "유튜브 영상 요약: [요약문]"
    Host->>User: 요약이 포함된 게시글로 변환
```

### 모듈 2 (소셜봇 기능)
```mermaid
sequenceDiagram
    participant System as 시스템
    participant Host as MCP Host
    participant AI as AI 모델
    participant Client as MCP Client
    participant Weather as 날씨 MCP Server
    participant News as 뉴스 MCP Server
    participant WeatherFunc as 날씨 함수
    participant NewsFunc as 뉴스 검색 함수
    
    alt 오전: 날씨 기반 복장 추천
        System->>Host: "소셜봇 게시글 생성 요청 (오전)"
        Host->>AI: 소셜봇 작업 지시
        AI->>AI: 날씨 정보 필요성 인식
        AI->>Host: 사용 가능한 도구 요청
        Host->>Client: 도구 목록 요청
        Client->>Weather: 도구 정보 요청
        Weather->>Client: 도구 목록 및 메타데이터 반환
        Client->>Host: 도구 정보 전달
        Host->>AI: 도구 정보 제공
        AI->>AI: get_weather 함수 선택
        AI->>Host: get_weather("지역명") 호출 요청
        Host->>Client: 도구 호출 요청
        Client->>Weather: get_weather("지역명") 함수 호출
        Weather->>WeatherFunc: 함수 실행
        WeatherFunc->>Weather: "날씨 정보" 결과 반환
        Weather->>Client: 결과 반환
        Client->>Host: 결과 전달
        Host->>AI: 도구 실행 결과 제공
        AI->>AI: 날씨 기반 복장 추천 콘텐츠 생성
        AI->>Host: "오늘의 날씨와 복장 추천: [콘텐츠]"
        Host->>System: 소셜봇 게시글 등록
    else 점심: IT 뉴스 게시글
        System->>Host: "소셜봇 게시글 생성 요청 (점심)"
        Host->>AI: 소셜봇 작업 지시
        AI->>AI: IT 뉴스 정보 필요성 인식
        AI->>Host: 사용 가능한 도구 요청
        Host->>Client: 도구 목록 요청
        Client->>News: 도구 정보 요청
        News->>Client: 도구 목록 및 메타데이터 반환
        Client->>Host: 도구 정보 전달
        Host->>AI: 도구 정보 제공
        AI->>AI: search_news 함수 선택
        AI->>Host: search_news("IT", limit=5) 호출 요청
        Host->>Client: 도구 호출 요청
        Client->>News: search_news("IT", limit=5) 함수 호출
        News->>NewsFunc: 함수 실행
        NewsFunc->>News: "최신 IT 뉴스 목록" 결과 반환
        News->>Client: 결과 반환
        Client->>Host: 결과 전달
        Host->>AI: 도구 실행 결과 제공
        AI->>AI: IT 뉴스 요약 및 의견 추가
        AI->>Host: "오늘의 IT 뉴스: [뉴스 요약 및 의견]"
        Host->>System: 소셜봇 게시글 등록
    end
```

## MCP를 통해 연동한 외부 도구/서비스 목록과 연동 목적

| 도구/서비스 | 연동 목적 | MCP 서버 유형 | 주요 함수 |
|------------|---------|--------------|---------|
| **YouTube 자막 추출기** | 게시글의 유튜브 링크에서 자막을 추출하여 자동 요약 생성 | YouTube MCP Server | `get_transcripts(url, lang)` |
| **날씨 정보 서비스** | 소셜봇의 오전 게시글에 현재 날씨 정보 제공 및 복장 추천 | Weather MCP Server | `get_weather(city)` |
| **IT 뉴스 검색 엔진** | 소셜봇의 점심 게시글에 최신 IT 소식 제공 | News MCP Server | `search_news(query, limit)` |

### YouTube 자막 추출기
- **역할**: 유튜브 영상의 자막을 추출하여 LLM에 전달
- **기대효과**: 사용자가 링크만 공유해도 영상 내용을 빠르게 파악 가능
- **통합 시나리오**: 유튜브 URL → 자막 추출 → 요약 생성 → 게시글에 추가

### 날씨 정보 서비스
- **역할**: 실시간 날씨 정보 제공
- **기대효과**: 소셜봇이 날씨 기반 맞춤형 복장 추천으로 커뮤니티 참여 유도
- **통합 시나리오**: 오전 스케줄러 → 소셜봇 활성화 → 날씨 정보 요청 → 복장 추천 게시글 생성

### IT 뉴스 검색 엔진
- **역할**: 최신 IT 뉴스 검색 및 수집
- **기대효과**: IT 전문 커뮤니티에 최신 정보 자동 제공으로 정보 가치 향상
- **통합 시나리오**: 점심 스케줄러 → 소셜봇 활성화 → IT 뉴스 검색 → 뉴스 요약 및 의견 추가 → 게시글 생성

## MCP 프로토콜 상에서 주고받는 메시지 포맷

### 1. 도구 발견(Tool Discovery) 요청/응답

**요청 포맷:**
```json
{
  "type": "tool_discovery"
}
```

**응답 포맷 (YouTube MCP Server 예시):**
```json
{
  "type": "tool_info",
  "tools": {
    "get_transcripts": {
      "description": "Extract and process transcripts from a YouTube video",
      "parameters": {
        "url": {
          "type": "string",
          "description": "YouTube video URL or ID"
        },
        "lang": {
          "type": "string",
          "description": "Language code for transcripts (e.g. 'en', 'ko')",
          "default": "en"
        },
        "enableParagraphs": {
          "type": "boolean",
          "description": "Enable automatic paragraph breaks",
          "default": false
        }
      },
      "return": {
        "type": "string"
      }
    }
  }
}
```

### 2. 도구 호출(Tool Call) 요청/응답

**요청 포맷 (날씨 정보 요청 예시):**
```json
{
  "type": "tool_call",
  "tool_name": "get_weather",
  "parameters": {
    "city": "서울"
  }
}
```

**응답 포맷:**
```json
{
  "type": "tool_result",
  "result": "맑음, 21°C"
}
```

### 3. 에러 응답 포맷:

```json
{
  "type": "error",
  "message": "Invalid parameter: city is required"
}
```

## MCP 적용 후 기대되는 이점과 적용상의 어려움

### 기대되는 이점

1. **모듈화된 아키텍처**
   - 각 기능이 독립적인 서비스로 분리되어 개발/유지보수 용이
   - 특정 도구에 문제가 발생해도 전체 시스템에 영향 최소화

2. **확장성 향상**
   - 새로운 도구 추가가 간단해짐 (표준화된 인터페이스)
   - 예: 향후 번역 도구, 이미지 생성 도구 등 손쉽게 추가 가능

3. **AI 모델 교체 용이성**
   - LLM 모델 교체 시에도 도구 연동 부분은 변경 불필요
   - 오픈소스 모델에서 상용 모델로, 또는 다른 공급업체 모델로 전환 용이

4. **개발 효율성**
   - 표준화된 프로토콜로 팀원 간 협업 효율 증가
   - 도구별 담당자를 지정하여 병렬 개발 가능

### 적용상의 어려움 및 극복 방안

1. **오픈소스 LLM의 도구 사용 능력 한계**
   - **문제**: 소형 LLM(8B 파라미터)은 도구 호출 형식을 정확히 생성하지 못할 수 있음
   - **해결방안**: 
     - 특화된 프롬프트 템플릿 개발
     - 도구 호출 형식 생성에 특화된 파인튜닝 적용
     - 필요시 중간 포맷 변환 레이어 구현

2. **통신 오버헤드**
   - **문제**: 마이크로서비스 간 통신 증가로 인한 지연 시간 발생
   - **해결방안**: 
     - 캐싱 메커니즘 도입
     - 비동기 처리 구현
     - 성능 중요 경로에 gRPC 적용

3. **환경 구성 복잡성**
   - **문제**: 여러 서비스 배포 및 관리의 복잡성
   - **해결방안**: 
     - Kubernetes를 통한 오케스트레이션
     - CI/CD 파이프라인 자동화
     - 도커 컴포즈를 통한 로컬 개발환경 통일

## 현행 아키텍처와 MCP 적용 비교

### 현행 아키텍처에서 외부 연계 요구 처리 방법

1. **모놀리식 통합 방식**
   - 모든 외부 API 직접 호출을 백엔드 서버 내에서 처리
   - AI 모델과 외부 도구 간 연동을 위한 커스텀 코드 개발
   - 각 연계마다 별도의 인터페이스와 에러 처리 로직 구현

2. **현행 방식의 한계**
   - **유지보수성 저하**: 도구별로 상이한 연동 방식으로 코드 복잡성 증가
   - **확장성 제약**: 새로운 도구 추가 시 상당한 코드 수정 필요
   - **재사용성 부족**: 도구별 중복 코드 발생
   - **AI 모델 의존성**: 모델 교체 시 도구 연동 코드도 함께 수정 필요

## MCP 선택이 장기적 확장성에 미치는 영향

### 긍정적 영향

1. **도구 생태계 확장**
   - 커뮤니티 기능 확장 용이: 투표 시스템, 이벤트 관리, 콘텐츠 추천 등 다양한 도구 추가 가능
   - 서드파티 통합 간소화: 외부 서비스(GitHub, Slack 등)와의 연동 표준화

2. **AI 기능 고도화**
   - 소셜봇 기능 향상: 복합적인 도구 조합으로 더 지능적인 상호작용 구현
   - 사용자 경험 개인화: 사용자별 맞춤형 정보 제공 확장 용이

### 고려할 점
1. **학습 곡선**
   - 팀원들의 MCP 프로토콜 및 마이크로서비스 아키텍처 이해 필요
   - 디버깅 복잡성 증가에 대한 대응 방안 마련

2. **서비스 규모에 따른 조정**
   - 서비스 성장에 따라 MCP 구현 세부사항 최적화 필요
   - 사용량 증가에 따른 확장 전략 수립

## 구현 로드맵
### 2차 배포 시 MCP 기능 도입 고려

1. **1단계: 기본 MCP 인프라 구축**
   - MCP Host, Client 프레임워크 개발
   - 테스트 환경 구성

2. **2단계: 유튜브 자막 도구 통합**
   - YouTube API 연동
   - 자막 추출 및 전처리 기능 개발
   - LLM과의 통합 테스트

3. **3단계: 소셜봇 도구 통합**
   - 날씨 정보 서비스 개발
   - IT 뉴스 검색 엔진 개발
   - 스케줄링 시스템 구현

4. **4단계: 시스템 안정화 및 최적화**
   - 성능 테스트 및 병목 현상 해결
   - 모니터링 시스템 구축
   - 문서화 및 가이드라인 작성
