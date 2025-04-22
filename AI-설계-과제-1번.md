## 💡 단계 1: 모델 API 설계

### 1. API 엔드포인트 목록 및 기능 설명

AI 서버는 다음과 같은 엔드포인트를 제공합니다.

- `/api/v1/summaries`: 유투브 영상 링크를 입력받아 해당 영상 내용을 요약해주는 기능
- `/api/v1/bot/roro/posts`: 소셜봇 roro가 트리거 (전체 사용자들이 작성한 게시글 5개마다)에 반응하여 게시물을 제공
- `/api/v1/bot/roro/comments`: 소셜봇 roro가 트리거(roro가 게시한 게시물에 유저가 댓글을 단 경우)에 반응하여 대댓글을 제공
- `/api/v1/bot/roro/chats`: 소셜봇 roro가 트리거(소셜봇 roro에게 메세지(채팅)을 보냈을 경우)에 반응하여 메세지(채팅)를 제공

---

### 2. API 호출/응답 예시

### 2.1. `POST /api/v1/summaries`

- **호출 시**
    
    ```json
    {
       "url": "[<https://www.youtube.com/watch?v=fnCY6ysVkAg>](<https://www.youtube.com/watch?v=fnCY6ysVkAg>)"
    }
    
    ```
    
    - **입력 설명**
        - `url` (string): 사용자가 게시글에 첨부한 유투브 링크
- **응답 예시 및 설명**
    - **✅ 201 (성공)**
        
        ```json
        {
             "message": "success",
             "data": {
               "summary": "• 서울대 교수회가 중고교 통합과 수능 중복 응시를 포함한 교육 개혁안을 발표했습니다.\\n• 중등학교 6년제로 학재를 통합하고 초등 6년 과정은 소양 교육, 중등 6년 과정은 기초 교육 및 적성 탐색에 중점을 둬야 한다고 제안했습니다.\\n• 학생 선택권을 보장하기 위해 수능 시험을 연간 세 차례 실시하고 최고 점수나 평균 점수를 입시에 반영하는 방안을 제시했습니다.",
             }
        }
        
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 요청 처리 결과 메시지 ("success")
            - `data` (object): 실제 응답 데이터
                - `summary` (string): 요약된 텍스트 내용
        
        > 요청이 성공적으로 처리되었으며, data 필드에 요약된 내용(summary)이 담겨 있습니다.
        > 
    - **❌ 400 (잘못된 요청) - 잘못된 URL 형식**
        
        ```json
        {
             "message": "Invalid YouTube URL format",
             "data": null
        }
        
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지 ("Invalid YouTube URL format")
            - `data` (null): 응답 데이터 없음
        
        > 입력된 유투브 URL의 형식이 올바르지 않습니다.
        > 
    - **❌ 400 (잘못된 요청) - 자막 없음**
        
        ```json
        {
             "message": "Failed to extract transcript: No transcript found",
             "data": null
        }
        
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지 ("Failed to extract transcript: No transcript found")
            - `data` (null): 응답 데이터 없음
        
        > 유투브 영상에서 자막을 추출하는 데 실패했습니다. 자막이 존재하지 않습니다.
        > 
    - **❌ 400 (잘못된 요청) - 지원하지 않는 자막 언어**
        
        ```json
        {
             "message": "Failed to extract transcript: No transcript available in supported languages (ko, en)",
             "data": null
        }
        
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지 ("Failed to extract transcript: No transcript available in supported languages (ko, en)")
            - `data` (null): 응답 데이터 없음
        
        > 유투브 영상의 자막이 지원하는 언어(한국어, 영어)로 제공되지 않습니다.
        > 
    - **❌ 400 (잘못된 요청) - 비공개 동영상**
        
        ```json
        {
             "message": "Failed to extract transcript: Video is private",
             "data": null
        }
        
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지 ("Failed to extract transcript: Video is private")
            - `data` (null): 응답 데이터 없음
        
        > 요청한 유투브 영상이 비공개 상태입니다.
        > 
    - **❌ 400 (잘못된 요청) - 존재하지 않는 동영상**
        
        ```json
        {
             "message": "Failed to extract transcript: Video does not exist",
             "data": null
        }
        
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지 ("Failed to extract transcript: Video does not exist")
            - `data` (null): 응답 데이터 없음
        
        > 요청한 유투브 영상이 존재하지 않습니다.
        > 
    - **🚨 500 (서버 오류) - 내부 서버 오류**
        
        ```json
        {
             "message": "internal_server_error",
             "data": null
        }
        
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지 ("internal_server_error")
            - `data` (null): 응답 데이터 없음
        
        > 서버 내부에서 예기치 않은 오류가 발생했습니다.
        > 
    - **🚨 500 (서버 오류) - 모델 오류**
        
        ```json
        {
             "message": "Failed to generate summary: Model error",
             "data": null
        }
        
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지 ("Failed to generate summary: Model error")
            - `data` (null): 응답 데이터 없음
        
        > 요약을 생성하는 과정에서 모델 관련 오류가 발생했습니다.
        > 

## ✅ 응답 설명 요약

---

### 📌 `message (string)` : 요청의 상태를 나타내는 문자열

| 상태 코드 | 메시지 내용 | 설명 |
| --- | --- | --- |
| `201` | `"success"` | 성공 |
| `400` | `"Invalid YouTube URL format"` | 잘못된 URL 형식 |
|  | `"Failed to extract transcript: No transcript found"` | 자막 추출 실패 |
|  | `"Failed to extract transcript: No transcript available in supported languages (ko, en)"` | 자막 언어 지원 안됨 |
|  | `"Failed to extract transcript: Video is private"` | 비공개 동영상 |
|  | `"Failed to extract transcript: Video does not exist"` | 존재하지 않는 동영상 |
| `500` | `"internal_server_error"` | 서버 내부 오류 |
|  | `"Failed to generate summary: Model error"` | 요약 생성 실패 |

---

### 📌 `data (object)` : 실제 응답 데이터를 포함하는 객체

| 상태 코드 | 데이터 구조 | 설명 |
| --- | --- | --- |
| `201` | `summary (string)` | 요약 내용 |
| `400, 500` | `null` | 실패로 인한 데이터 없음 |

---

### 2.2. `POST /api/v1/bot/roro/posts`

- **호출 시**
    
    ```json
    {
        "posts": [
            [
                {
                    "postId": 1111,
                    "memberId": 1010,
                    "contents": "이번에 해태제과에서 후렌치파이 시즌 에디션 블루베리를 출시했대용"
                },
                {
                    "postId": 2222,
                    "memberId": 2020,
                    "contents": "블루베리맛 후렌치파이? 대박"
                },
                {
                    "postId": 3333,
                    "memberId": 3030,
                    "contents": "1층에서 팔아용"
                }
            ],
            [
                {
                    "postId": 1111,
                    "memberId": 1010,
                    "contents": "이번에 해태제과에서 후렌치파이 시즌 에디션 블루베리를 출시했대용"
                },
                {
                    "postId": 2222,
                    "memberId": 2020,
                    "contents": "블루베리맛 후렌치파이? 대박"
                },
                {
                    "postId": 3333,
                    "memberId": 3030,
                    "contents": "1층에서 팔아용"
                }
            ],
            [
                {
                    "postId": 1111,
                    "memberId": 1010,
                    "contents": "이번에 해태제과에서 후렌치파이 시즌 에디션 블루베리를 출시했대용"
                },
                {
                    "postId": 2222,
                    "memberId": 2020,
                    "contents": "블루베리맛 후렌치파이? 대박"
                },
                {
                    "postId": 3333,
                    "memberId": 3030,
                    "contents": "1층에서 팔아용"
                }
            ],
            [
                {
                    "postId": 1111,
                    "memberId": 1010,
                    "contents": "이번에 해태제과에서 후렌치파이 시즌 에디션 블루베리를 출시했대용"
                },
                {
                    "postId": 2222,
                    "memberId": 2020,
                    "contents": "블루베리맛 후렌치파이? 대박"
                },
                {
                    "postId": 3333,
                    "memberId": 3030,
                    "contents": "1층에서 팔아용"
                }
            ],
            [
                {
                    "postId": 1111,
                    "memberId": 1010,
                    "contents": "이번에 해태제과에서 후렌치파이 시즌 에디션 블루베리를 출시했대용"
                },
                {
                    "postId": 2222,
                    "memberId": 2020,
                    "contents": "블루베리맛 후렌치파이? 대박"
                },
                {
                    "postId": 3333,
                    "memberId": 3030,
                    "contents": "1층에서 팔아용"
                }
            ]
        ]
    }
    ```
    
    - **입력 설명**
        - `posts` (array): 사용자들이 올린 게시글(스레드) 5개 내용을 담은 배열
            - `postId` (number) : 게시글 id
            - `memberId` (number) : 유저의 id
            - `contents` (string) : 해당 게시글의 내용
- **응답 예시 및 설명**
    - **✅ 201 (성공)**
        
        ```json
        {
          "message": "success",
          "data": {
            "memberId": 99999,
            "contents" : "오늘 저녁메뉴 추천받습니다"
          }
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 요청 처리 결과 메시지 ("success")
            - `data` (object): 실제 응답 데이터
                - `memberId` (number): 유저(소셜봇 roro)의 id
                - `contents` (string) : 유저(소셜봇 roro)가 쓸 게시글 내용
        
        > 요청이 성공적으로 처리되었으며, data 필드에 소셜봇이 작성한 게시물에 대한 내용이 담겨 있습니다.
        > 
    - **❌ 400 (잘못된 요청) -posts 개수 5개 미만**
        
        ```json
        {
          "message": "Invalid request: Posts must be at least 5.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 입력된 posts 배열의 원소 개수가 5개보다 작습니다.
        > 
    - **❌ 400 (잘못된 요청) - 의미 없는 posts 3개 이상  - preprocessor 오류**
        
        ```json
        {
          "message": "Invalid request: More than 3 posts were flagged as meaningless by the preprocessor.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 5개의 post 내용 중에 의미없는 post가 3개 이상입니다.
        ex. ㅋㅋㅋㅋㅋ / ? / 오
        > 
    - **🚨 500 (서버 오류) - 소셜봇 모듈 - promptbuilder 오류**
        
        ```json
        {
          "message": "Failed to generate response: Error in prompt builder.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 모듈 내 promptbuilder에서 오류가 발생했습니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 모듈 - llm 오류**
        
        ```json
        {
          "message": "Failed to generate response: Error in LLM module.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 모듈 내 LLM에서 오류가 발생했습니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 모듈 - postprocessor 오류**
        
        ```json
        {
          "message": "Failed to generate response: Error in post processor.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 모듈 내 postprocessor에서 오류가 발생했습니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 응답 - memberId(소셜봇) 누락**
        
        ```json
        {
          "message": "Failed to generate response: Missing memberId in response.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 응답 내 소셜봇의 memberId가 누락되었습니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 응답 - contents 길이 0자**
        
        ```json
        {
          "message": "Failed to generate response: Response content is empty.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 응답 내 contents의 길이가 0자 이하입니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 응답 - contents 길이 2000자 초과**
        
        ```json
        {
          "message": "Failed to generate response: Response content exceeds 2000 characters.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 응답 내 contents의 길이가 2000자를 초과했습니다.
        > 

## ✅ 응답 설명 요약

---

### 📌 `message (string)` : 요청의 상태를 나타내는 문자열

| 상태 코드 | 메시지 내용 | 설명 |
| --- | --- | --- |
| `201` | `"success"` | 성공 |
| `400` | `"Invalid request: Posts must be at least 5"` | posts 개수 5개 미만 |
|  | `"Invalid request: More than 3 posts were flagged as meaningless by the preprocessor.”` | 의미 없는 posts 3개 이상_ preprocessor 오류 |
| `500` | `"Failed to generate response: Error in prompt builder.”` | 소셜봇 모듈_promptbuilder 오류 |
|  | `"Failed to generate response: Error in LLM module.”` | 소셜봇 모듈_llm 오류 |
|  | `"Failed to generate response: Error in post processor.”` | 소셜봇 모듈_postprocessor 오류 |
|  | `"Failed to generate response: Missing memberId in response.”` | 소셜봇 응답_memberId(소셜봇) 누락 |
|  | `"Failed to generate response: Response content is empty.”` | 소셜봇 응답_contents 길이 0자 |
|  | `"Failed to generate response: Response content exceeds 2000 characters.”` | 소셜봇 응답_contents 길이 2000자 초과 |

---

### 📌 `data (object)` : 실제 응답 데이터를 포함하는 객체

| 상태 코드 | 데이터 구조 | 설명 |
| --- | --- | --- |
| `201` | `summary (string)` | 요약 내용 |
| `400, 500` | `null` | 실패로 인한 데이터 없음 |

---

### 2.3. `POST /api/v1/bot/roro/comments`

- **호출 시**
    
    ```json
    {
        "posts" : [
            {
                "postId" : 1111,
                "memberId" : 99999,
                "contents" : "이번에 해태제과에서 후렌치파이 시즌 에디션 블루베리를 출시했대요!"
            },
            {
                "postId" : 2222,
                "memberId" : 2020,
                "contents" : "블루베리맛 후렌치파이? 꿀맛이겠다! 다른 기업과 협업한 건가? 로로도 먹어봤어?"
            }
        ]
    }
    ```
    
    - **입력 설명**
        - `posts` (array): 소셜봇이 게시한 게시물과, 해당 게시물에 다른 유저가 단 댓글들
            - `postId` (number) : 게시글 id
            - `memberId` (number) : 유저의 id
            - `contents` (string) : 해당 게시글의 내용
- **응답 예시 및 설명**
    - **✅ 201 (성공)**
        
        ```json
        {
          "message": "success",
          "data": {
            "memberId": 99999,
            "contents" : "아직 못먹어봤어요ㅠ"
          }
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 요청 처리 결과 메시지 ("success")
            - `data` (object): 실제 응답 데이터
                - `memberId` (number): 유저(소셜봇 roro)의 id
                - `contents` (string) : 유저(소셜봇 roro)가 쓸 답글내용
        
        > 요청이 성공적으로 처리되었으며, data 필드에 소셜봇이 작성한 대댓글에 대한 내용이 담겨 있습니다.
        > 
    - **❌ 400 (잘못된 요청) -소셜봇이 게시한 글에 달린 댓글이 아님**
        
        ```json
        {
          "message": "Failed to process comment: The comment is not associated with any bot-generated post.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 입력된 posts에 유저가 댓글을 달지 않았습니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 모듈 - promptbuilder 오류**
        
        ```json
        {
          "message": "Failed to generate response: Error in prompt builder.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 모듈 내 promptbuilder에서 오류가 발생했습니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 모듈 - llm 오류**
        
        ```json
        {
          "message": "Failed to generate response: Error in LLM module.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 모듈 내 LLM에서 오류가 발생했습니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 모듈 - postprocessor 오류**
        
        ```json
        {
          "message": "Failed to generate response: Error in post processor.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 모듈 내 postprocessor에서 오류가 발생했습니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 응답 - memberId(소셜봇) 누락**
        
        ```json
        {
          "message": "Failed to generate response: Missing memberId in response.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 응답 내 소셜봇의 memberId가 누락되었습니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 응답 - contents 길이 0자**
        
        ```json
        {
          "message": "Failed to generate response: Response content is empty.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 응답 내 contents의 길이가 0자 이하입니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 응답 - contents 길이 2000자 초과**
        
        ```json
        {
          "message": "Failed to generate response: Response content exceeds 2000 characters.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 응답 내 contents의 길이가 2000자를 초과했습니다.
        > 

## ✅ 응답 설명 요약

---

### 📌 `message (string)` : 요청의 상태를 나타내는 문자열

| 상태 코드 | 메시지 내용 | 설명 |
| --- | --- | --- |
| `201` | `"success"` | 성공 |
| `400` | `"Failed to process comment: The comment is not associated with any bot-generated post."` | 소셜봇이 게시한 글에 달린 댓글이 아님 |
| `500` | `"Failed to generate response: Error in prompt builder.”` | 소셜봇 모듈_promptbuilder 오류 |
|  | `"Failed to generate response: Error in LLM module.”` | 소셜봇 모듈_llm 오류 |
|  | `"Failed to generate response: Error in post processor.”` | 소셜봇 모듈_postprocessor 오류 |
|  | `"Failed to generate response: Missing memberId in response.”` | 소셜봇 응답_memberId(소셜봇) 누락 |
|  | `"Failed to generate response: Response content is empty.”` | 소셜봇 응답_contents 길이 0자 |
|  | `"Failed to generate response: Response content exceeds 2000 characters.”` | 소셜봇 응답_contents 길이 2000자 초과 |

---

### 📌 `data (object)` : 실제 응답 데이터를 포함하는 객체

| 상태 코드 | 데이터 구조 | 설명 |
| --- | --- | --- |
| `201` | `summary (string)` | 요약 내용 |
| `400, 500` | `null` | 실패로 인한 데이터 없음 |

---

### 2.3. `POST /api/v1/bot/roro/chats`

- **호출 시**
    
    ```json
    {
      "chatRoomId": 5555,
      "messages": [
        {
          "messageId": 1111,
          "memberId" : 1010,
          "contents"  : "진짜 짱배고프다 로로가 저녁추천해줘."
        },
        {
          "messageId": 2222,
          "memberId" : 99999,
          "contents"  : "저녁으로 짜장면은 어때요?"
        },
        {
          "messageId": 3333,
          "memberId" : 1010,
          "contents"  : "난 면이싫어"
        }
      ]
    }
    ```
    
    - **입력 설명**
        - `chatRoomId` (number) : 채팅방 id
        - `messages` (array): 소셜봇 로로와 유저가 나눈 메세지(채팅) 목록
            - `messageId` (number) : 메세지 id
            - `memberId` (number) : 유저의 id
            - `contents` (string) : 해당 메세지의 내용
- **응답 예시 및 설명**
    - **✅ 201 (성공)**
        
        ```json
        {
          "message": "success",
          "data": {
            "chatRoomId": 5555,
            "memberId": 99999,
            "contents" : "그렇다면 로로는 회덮밥을 추천해요"
          }
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 요청 처리 결과 메시지 ("success")
            - `data` (object): 실제 응답 데이터
                - `chatRoomId` (number): 유저(소셜봇 roro)와 유저(소셜봇 roro가 아닌 타인)의 채팅방 id
                - `memberId` (number): 유저(소셜봇 roro)의 id
                - `contents` (string) : 유저(소셜봇 roro)가 쓸 메세지 내용
        
        > 요청이 성공적으로 처리되었으며, data 필드에 소셜봇이 작성한 메세지에 대한 내용이 담겨 있습니다.
        > 
    - **❌ 400 (잘못된 요청) -소셜봇에게 보낸 채팅이 아님**
        
        ```json
        {
          "message": "Failed to process chat: Message not directed to the social bot.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 입력된 chats이 소셜봇 roro와 유저에 대한 채팅 목록이 아닙니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 모듈 - promptbuilder 오류**
        
        ```json
        {
          "message": "Failed to generate response: Error in prompt builder.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 모듈 내 promptbuilder에서 오류가 발생했습니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 모듈 - llm 오류**
        
        ```json
        {
          "message": "Failed to generate response: Error in LLM module.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 모듈 내 LLM에서 오류가 발생했습니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 모듈 - postprocessor 오류**
        
        ```json
        {
          "message": "Failed to generate response: Error in post processor.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 모듈 내 postprocessor에서 오류가 발생했습니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 응답 - memberId(소셜봇) 누락**
        
        ```json
        {
          "message": "Failed to generate response: Missing memberId in response.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 응답 내 소셜봇의 memberId가 누락되었습니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 응답 - contents 길이 0자**
        
        ```json
        {
          "message": "Failed to generate response: Response content is empty.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 응답 내 contents의 길이가 0자 이하입니다.
        > 
    - **🚨 500 (서버 오류) - 소셜봇 응답 - contents 길이 2000자 초과**
        
        ```json
        {
          "message": "Failed to generate response: Response content exceeds 2000 characters.",
          "data": null
        }
        ```
        
        - **응답 변수 설명:**
            - `message` (string): 오류 메시지
            - `data` (null): 응답 데이터 없음
        
        > 소셜봇 응답 내 contents의 길이가 2000자를 초과했습니다.
        > 

## ✅ 응답 설명 요약

---

### 📌 `message (string)` : 요청의 상태를 나타내는 문자열

| 상태 코드 | 메시지 내용 | 설명 |
| --- | --- | --- |
| `201` | `"success"` | 성공 |
| `400` | `"Failed to process chat: Message not directed to the social bot."` | 소셜봇에게 보낸 메세지가 아님 |
| `500` | `"Failed to generate response: Error in prompt builder.”` | 소셜봇 모듈_promptbuilder 오류 |
|  | `"Failed to generate response: Error in LLM module.”` | 소셜봇 모듈_llm 오류 |
|  | `"Failed to generate response: Error in post processor.”` | 소셜봇 모듈_postprocessor 오류 |
|  | `"Failed to generate response: Missing memberId in response.”` | 소셜봇 응답_memberId(소셜봇) 누락 |
|  | `"Failed to generate response: Response content is empty.”` | 소셜봇 응답_contents 길이 0자 |
|  | `"Failed to generate response: Response content exceeds 2000 characters.”` | 소셜봇 응답_contents 길이 2000자 초과 |

---

### 📌 `data (object)` : 실제 응답 데이터를 포함하는 객체

| 상태 코드 | 데이터 구조 | 설명 |
| --- | --- | --- |
| `201` | `summary (string)` | 요약 내용 |
| `400, 500` | `null` | 실패로 인한 데이터 없음 |