# AI 모델 서비스 설계 문서

## 단계 1: 모델 API 설계

### 1. API 엔드포인트 목록과 기능 설명
AI 서버는 `/api/v1/summarize`, `/api/bot/roro/posts`, `/api/bot/roro/mentions`, `/api/bot/roro/chats` 이렇게 네 가지의 엔드포인트를 제공한다.

- `/api/v1/summarize` 는 유투브 영상 링크를 입력받아 해당 유투브 동영상을 요약해주는 기능이다.
- `/api/bot/roro/posts` 는 소셜봇 roro가 게시물을 작성하는 기능이다. 
- `/api/bot/roro/mentions` 는 소셜봇 roro가 답글을 작성하는 기능이다. 
- `/api/bot/roro/chats`는 소셜봇 roro가 채팅 답변을 작성하는 기능이다. 

### 2. API의 입력과 출력 형식 명세
API는 JSON 형태의 POST 요청을 통해 입력을 받고, JSON 형식의 응답을 반환한다.

`/api/v1/summarize` 예시

> 입력
> ```python
> {
>     "url": str
> }
> ```
> 출력
> ```python
> {
>     "message": str,
>     "data": {
>         "summary": str,
>         "video_id": str,
>         "confidence": float
>          },
>     "processing_time": float
>     "video_id_extraction_time": float
>     "transcript_extraction_time": float
> }
> ```

`/api/bot/roro/posts` 예시

> 입력
> ```python
> {
>     "postList" = [
>         [
>             {
>             "postId" : int,
>             "userId" : int,
>             "contents" : text,
>              },
>             ...
>         ],
>         ...(이런식으로 5개의 스레드 리스트)
>     ]
> }
> ```
> 출력
> ```python
> {
>     "status": : str,
>     "botId": str,
>     "contents" : text
> }
> ```

`/api/bot/roro/mentions` 예시

> 입력
> ```python
> {
>     "postList" = [
>         {
>             "postId" : int,
>             "userId" : int,
>             "contents" : text,
>         },
>         {
>             "postId" : int,
>             "userId" : int,
>             "contents" : text,
>         }
>     ]
> }
> ```
> 출력
> ```python
> {
>     "status": : str,
>     "botId": str,
>     "contents" : text
> }
> ```

`/api/bot/roro/chats` 예시

> 입력
> ```python
> {
>   "chatId" : int,
>   "userId" : int,
>   "contents" : text,
> }
> ```
> 출력
> ```python
> {
>     "status": : str,
>     "botId": str,
>     "contents" : text
> }
> ```

### 3. 서비스 전체 구조에서의 역할과 연동 관계
AI 서버는 백엔드로부터 REST API를 통해 요청을 받아, 각각의 기능을 수행한다.

- `/api/v1/summarize` 는 유저가 게시글 작성 시 호출되며 게시글 요약 기능을 제공한다.
- `/api/bot/roro/posts`는 소셜봇 roro가 트리거(전체 사용자들이 작성한 게시글 5개 마다)에 반응하여 게시물을 제공한다.
- `/api/bot/roro/mentions` 는 소셜봇 roro가 트리거(멘션으로 소셜봇 roro를 부르는 경우)에 반응하여 답글을 제공한다. 
- `/api/bot/roro/chats`는 소셜봇 roro가 트리거(소셜봇 roro에게 dm을 보냈을 경우)에 반응하여 채팅 답변을 제공한다.

### 4. API 호출/응답 예시
`/api/v1/summarize` 호출 시 
> 입력 예시
> ```python
> {
>    "url": "https://www.youtube.com/watch?v=fnCY6ysVkAg"
> }
> ```
> 응답 예시
>
>`201`
> ```python
>{
>      "message": "success",
>      "data": {
>        "summary": "• 서울대 교수회가 중고교 통합과 수능 중복 응시를 포함한 교육 개혁안을 발표했습니다.\n• 중등학교 6년제로 학재를 통합하고 초등 6년 과정은 소양 교육, 중등 6년 과정은 기초 교육 및 적성 탐색에 중점을 둬야 한다고 제안했습니다.\n• 학생 선택권을 보장하기 위해 수능 시험을 연간 세 차례 실시하고 최고 점수나 평균 점수를 입시에 반영하는 방안을 제시했습니다。",
>        "video_id": "fnCY6ysVkAg",
>        "confidence": 0.95
>      },
>      "processing_time": 34.06225824356079,
>      "video_id_extraction_time": 0.000010967254638671875,
>      "transcript_extraction_time": 1.0393290519714355
>}
> ```
>`400`
>```python 
>{
>      "message": "invalid_request",
>      "data": {
>        "error": "Invalid YouTube URL",
>      },
>      "processing_time": 0.0004398822784423828,
>      "video_id_extraction_time": 0.0004379749298095703,
>      "transcript_extraction_time": 0
>}
> ```
>`500`
>```python
>{
>      "message": "internal_server_error",
>      "data": null,
>      "processing_time": 1.0266060829162598,
>      "video_id_extraction_time": 0.00022792816162109375,
>      "transcript_extraction_time": 0
>}
>```

`/api/bot/roro/posts` 호출 시 
> 입력 예시
> ```python
> {
>     "postList" = [
>         [
>             {"postId" : 0001,
>             "userId" : 1010,
>             "contents" : "이번에 해태제과에서 후렌치파이 시즌 에디션 블루베리를 출시했대용",
>              },
>             {"postId" : 0002,
>             "userId" : 2020,
>             "contents" : "블루베리맛 후렌치파이? 대박",
>              },
>             {"postId" : 0003,
>             "userId" :3030,
>             "contents" : "1층에서 팔아용",
>              }, 
>         ],
>         ...(이런식으로 5개의 스레드 리스트)
>     ]
> }
> ```
> 응답 예시
> 
> `201`
> ```python
> {
>     "status": : "posted",
>     "botId": "roro",
>     "contents" : "맛있겠다! 저도 먹고 싶어요"
> }
> ``` 
> `400`
> ```python
> {
>     "status": : "invalid_request",
>     "botId": "roro",
>     "contents" : null
> }
> ```
> `500`
> ```python
> {
>     "status": : "internal_server_error",
>     "botId": "roro",
>     "contents" : null
> }
> ```

`/api/bot/roro/mentions` 호출 시 
> 입력 예시
> ```python
> {
>     "postList" = [
>         {
>             "postId" : 0001,
>             "userId" : 1010,
>             "contents" : "이번에 해태제과에서 후렌치파이 시즌 에디션 블루베리를 출시했는데, 진짜 맛있더라!",
>         },
>         {
>             "postId" : 0002,
>             "userId" : 2020,
>             "contents" : "블루베리맛 후렌치파이? 꿀맛이겠다! 다른 기업과 협업한 건가? 로로도 먹어봤어? @로로",
>         }
>     ]
> }
> ```
> 응답 예시
> 
> `201`
> ```python
> {
>   "status": "posted",
>   "botId": "roro",
>   "contents" : "아직 못먹어봤어요ㅠ"
> }
> ``` 
> `400`
> ```python
> {
>     "status": : "invalid_request",
>     "botId": "roro",
>     "contents" : null
> }
> ```
> `500`
> ```python
> {
>     "status": : "internal_server_error",
>     "botId": "roro",
>     "contents" : null
> }
> ```

`/api/bot/roro/chats` 호출 시 
> 입력 예시
> ```python
> {
>   "chatId" : 0001,
>   "userId" : 1010,
>   "contents" : "로로야 나 짱배고파",
> }
> ```
> 응답 예시
> 
> `201`
> ```python
> {
>   "status": "posted",
>   "botId": "roro",
>   "contents" : "오랜만에 채팅하네요, astra.ka!"
> }
> ``` 
> `400`
> ```python
> {
>     "status": : "invalid_request",
>     "botId": "roro",
>     "contents" : null
> }
> ```
> `500`
> ```python
> {
>     "status": : "internal_server_error",
>     "botId": "roro",
>     "contents" : null
> }
> ```


## 단계 2: 모델 추론 성능 최적화

### 1) 유튜브 링크를 통한 동영상 요약

#### 1. 기존 모델 추론의 성능 지표

모델 선택: `QWEN2.5/7b`
- 답변 정확성 
  - ✅ 프롬포트의 출력 형식을 지켰는가?
  - ✅ 단순 유투브 자막 나열이 아닌 핵심 내용을 요약하였는가?
- 답변 지연성
  - ❌ 1분 길이의 유투브 동영상 요약하는 데 걸린 시간: 40s

#### 2. 식별된 성능 병목 요소와 분석 내용

📍 병목 구간: **모델 추론 시간 (40초 소요)**
- 테스트 모델: `Qwen2.5-7B`
- 입력 내용: 1분 분량의 YouTube 자막 (약 500~1000 tokens 수준)
- 처리 시간:
  - **텍스트 불러오기** (I/O): 약 0.8초
  - **텍스트 요약 생성** (LLM 추론): 약 **40초**

🔎 분석 내용
- **모델 규모로 인한 병목**
  - `Qwen2.5-7B`는 70억 파라미터 모델로, 추론 시 연산량이 매우 큼.
  - 자막 길이는 짧지만, 모델 전체가 메모리에 올라가고 attention mechanism이 전체 토큰을 고려하면서 시간이 급증.
- **단일 요청 처리 구조**
  - 배치 처리 없이 한 번에 단일 요청을 순차 처리함.
- **하드웨어 자원 한계**
  - 로컬 환경(GPU 미사용 또는 일반적인 서버 GPU 사용)일 경우, 최적화되지 않은 상태에서 LLM 추론 지연이 심각하게 나타남.

#### 3. 최적화 기법의 구체적인 계획

(1) **모델 경량화 (Model Compression)**
- **전략**: 원본 7B 모델 대신, **보다 작은 open-source LLM 사용**
- **후보 모델**:
  - `Qwen1.5-1.8B` 또는 `LLaMA2-3B`, `Phi-2`, `TinyLlama`, `Mistral-7B (optimized)` 등
- **선택 기준**:
  - 적절한 context window (512~2048 tokens 이상)
  - 텍스트 요약 성능이 검증된 모델
- **이유**:
  - 모델 크기 축소 → 추론 속도 향상
  - RAM/GPU 메모리 사용량 감소 → 서비스 안정성 향상

(2) **온디맨드 로딩 최적화**
- **전략**: 서버 부팅 시 모델을 메모리에 미리 로딩 (cold-start 방지)
- **이유**:
  - 매 요청마다 모델을 불러오는 오버헤드를 줄여 cold-start latency 제거

(3) **하드웨어 가속 최적화**
- **전략**: TorchScript 또는 **ONNX + ONNX Runtime**, 또는 `vLLM`, `TensorRT` 활용
- **이유**:
  - GPU 추론시 연산 최적화를 통해 추론 시간 수 배 개선 가능
  - TorchScript: PyTorch에서 바로 추론 최적화 가능
  - ONNX: 다양한 플랫폼에서 가속기 최적화 지원
  - vLLM: LLM 추론 전용 엔진, dynamic batching 및 parallel decoding 지원

(4) **요약 길이와 토큰 제한 설정**
- **전략**: 입력 자막에서 핵심 요약만 생성하도록 `max_tokens`, `temperature` 제한
- **이유**:
  - 불필요한 생성 길이 방지 → 처리 시간 단축
  - 요약 스타일을 짧고 명확하게 유도

#### 4. 최적화 적용 후의 기대 성능

| 항목 | 최적화 전 | 최적화 후 (예상) |
|------|-----------|------------------|
| 추론 시간 | 40초 | **3~5초** |
| 메모리 사용량 | 약 16~20GB (7B) | 4 ~ 8GB (1 ~ 3B 모델) |
| 자막 요약 정확도 | 높음 (그러나 느림) | 중간 이상 (하지만 실시간 수준) |
| 사용자 만족도 | 낮음 (느린 응답) | 높음 (즉시성 확보) |
| 비용 효율 | 낮음 | **GPU 자원 절감으로 효율적** |

> 🔁 **결론**: 현재 서비스 목적(링크 포함 게시글의 요약)에서 `7B` 모델은 과한 연산을 요구하며, 경량화 + 가속화 + 적절한 요약 전략을 통해 5초 이내 응답이 가능한 구조로 최적화 필요.

---
### 2) 소셜봇
> **모델 버전**: LLaMA 3.1 8B (Meta)
> **인프라 환경**: GCP T4 (16GB VRAM)

#### 1. 기존 모델 추론의 성능 지표

| 항목                           | 수치 (GCP T4 기준)         |참고링크         |
|--------------------------------|-----------------------------|-----------------------------|
| 모델 크기                      | 8B                          | - |
| 단일 요청 응답 시간            | 평균 3.7초                  |T4 환경에서 0.43~1.41 tokens/s 속도, 3.7초는 프롬프트 길이에 따라 달라질 가능성 있음. [link](https://parseur.com/blog/blog-llama3-performance-cost)|
| Cold start 시간                | 약 40초                     | [link](https://bentoml.com/blog/cold-starting-llms-on-kubernetes-in-under-30-seconds)|
| GPU 메모리 사용량              | 16GB                  |[link](https://huggingface.co/blog/llama31)|
| 처리량 (Throughput)           | 약 1.2 req/sec              |[link](https://parseur.com/blog/blog-llama3-performance-cost)|
| 10명 동시 요청 시 평균 시간     | 평균 5초 이상               |[link](https://parseur.com/blog/blog-llama3-performance-cost)|


#### 2. 식별된 성능 병목 요소와 원인 분석

> **“우리 서비스는 실시간 대화형 챗봇이기 때문에, 지연 시간이 곧 이탈로 이어질 수 있습니다.”**  
> **그래서 가장 먼저 추론 latency와 동시 요청 수용량에 집중했습니다.**

| 병목 요소           | 원인 설명 |
|--------------------|-----------|
| **추론 지연**       | 8B 모델은 GCP T4에서 연산량이 커서 응답 시간이 느림 |
| **낮은 동시 처리량** | VRAM이 16GB로 제한되어 있어 동시에 처리 가능한 요청 수가 2~3건 내외 |
| **Cold start 지연** | 모델이 메모리에 로딩되는 데 시간이 오래 걸림 |
| **중복 요청의 재연산** | 동일한 입력에도 매번 모델 추론이 반복되어 불필요한 계산 낭비 발생 |


#### 3. 최적화 기법과 구체적인 계획

> 실시간 대화 응답을 위해 모델 추론 속도와 자원 효율을 동시에 높여야 한다.  
> 응답 시간이 길어지면 사용자 경험이 나빠지고, 한 서버에서 처리할 수 있는 유저 수가 제한된다.  
> 실제 테스트에서 10명 동시 요청 시 latency가 5초를 초과하며, cold start도 평균 30초 이상 걸릴것으로 예상된다.


##### 3-1. 4-bit 양자화

| 항목                  | 적용 전       | 적용 후 (예상) |
|-----------------------|----------------|----------------|
| 모델 정밀도           | float16         | int4 (4bit)     |
| GPU 메모리 사용량     | 12~15GB         | 6~8GB           |
| 단일 응답 시간        | 평균 3.7초       | 2.5~3.0초       |
| 동시 요청 수용량      | 2~3명           | 6~8명           |

> **왜 적용했는가?**  
> 4bit 양자화는 자원 부담이 큰 GCP T4 환경에서 유일하게 처리량을 늘릴 수 있는 방법이며, 체감 속도도 함께 개선됩니다.


##### 3-2. LoRA 어댑터 분리 서빙

| 항목                  | 적용 전     | 적용 후 (예상) |
|-----------------------|--------------|----------------|
| Cold start 시간       | 약 40초       | 20초 이하        |
| 모델 교체 유연성      | 없음          | 페르소나 교체 가능 |
| 초기화 메모리 부담    | 큼            | 작음            |

> **왜 적용했는가?**  
> LoRA 구조는 추론 모델을 매번 전체 로딩하지 않고, 필요한 어댑터만 교체해 빠르게 초기화할 수 있어 cold start를 대폭 줄일 수 있습니다.


##### 3-3. 응답 캐싱 및 비동기 처리

| 전략                    | 기대 효과 |
|-------------------------|------------|
| Redis 응답 캐싱 적용    | FAQ 유사 응답은 0.3~0.5초 이내 처리 가능 |
| Celery 기반 비동기 큐   | 요청 폭주에도 안정 처리 가능 |

> **왜 적용했는가?**  
> 소셜봇에 요청이 몰리는 상황에서도 비동기 처리로 안정성을 높일 수 있습니다.


#### 4. 최적화 적용 후 기대 성능

| 항목                    | 기존 상태     | 최적화 후 (예상)   |
|-------------------------|----------------|--------------------|
| 단일 요청 응답 시간     | 평균 3.7초       | 2.5~3.0초           |
| Cold start 시간         | 40초 이상        | 20초 이하            |
| GPU 메모리 사용량       | 16GB          | 6~8GB               |
| 처리량 (throughput)     | 약 1.2 req/sec   | 3.5 req/sec 이상     |
| 캐시 응답 처리 시간     | 없음             | 0.3~0.5초           |
| 동시 유저 수용량 (T4)   | 2~3명            | 8~10명              |


#### 결론

> **“저희 서비스는 짧은 시간 안에 많은 유저의 메시지에 응답해야 하는 SNS형 챗봇입니다.”**  
> 따라서 모델 추론 성능은 단순히 빠르기만 해서는 안 되며, **메모리 효율, cold start 속도, 반복 요청 대응력**을 모두 고려해야 했습니다.  
> 이를 위해 저희는 **4bit 양자화**, **LoRA 구조 분리**, **응답 캐싱**, **비동기 처리**를 적용할 예정입니다.



## 단계 3: 서비스 아키텍처 모듈

`유튜브 링크를 통한 동영상 요약` 흐름도(로직)
```mermaid
graph TD
    A[API 요청 시작] --> B[URL 유효성 검사]
    B -->|유효하지 않은 URL| C[400 에러 반환]
    B -->|유효한 URL| D[Video ID 추출]
    D --> E[자막 추출 시도]
    E -->|자막 추출 실패| F[400 에러 반환]
    E -->|자막 추출 성공| G[요약 생성 시도]
    G -->|요약 생성 실패| H[500 에러 반환]
    G -->|요약 생성 성공| I[201 성공 응답 반환]
    
    subgraph 에러 처리
    C --> J[에러 응답 구조]
    F --> J
    H --> J
    end
    
    subgraph 성공 응답
    I --> K[성공 응답 구조]
    end
    
    subgraph 응답 구조
    J[에러 응답]
    K[성공 응답]
    end 
```

### 1. 모듈화 적용 후 새롭게 설계된 서비스 아키텍처 다이어그램
### 2. 각 모듈의 책임과 기능
### 3. 모듈 간 인터페이스 설계 내용
### 4. 모듈화로 기대되는 효과
### 5. 모듈화된 설계가 텐텐의 서비스에 부합하는 근거
