## 💡 단계 1: 모델 API 설계

### 1. API 엔드포인트 목록 및 기능 설명

AI 서버는 다음과 같은 엔드포인트를 제공합니다.

- `/api/v1/summaries`: 유투브 영상 링크를 입력받아 해당 영상 내용을 요약해주는 기능
- `/api/v1/bot/roro/posts`: 소셜봇 roro가 트리거 (전체 사용자들이 작성한 게시글 5개마다)에 반응하여 게시물을 제공
- `/api/v1/bot/roro/mentions`: 소셜봇 roro가 트리거 (멘션으로 소셜봇 roro를 부르는 경우)에 반응하여 답글을 제공
- `/api/v1/bot/roro/chats`: 소셜봇 roro가 트리거 (소셜봇 roro에게 DM을 보냈을 경우)에 반응하여 채팅 답변을 제공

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





## 단계 1: 모델 API 설계

### 1. API 엔드포인트 목록과 기능 설명
AI 서버는 `/api/v1/summaries`, `/api/v1/bot/roro/posts`, `/api/v1/bot/roro/mentions`, `/api/v1/bot/roro/chats` 이렇게 네 가지의 엔드포인트를 제공한다.

- `/api/v1/summaries` 는 유투브 영상 링크를 입력받아 해당 유투브 동영상을 요약해주는 기능이다.
- `/api/v1/bot/roro/posts`는 소셜봇 roro가 트리거(전체 사용자들이 작성한 게시글 5개 마다)에 반응하여 게시물을 제공한다.
- `/api/v1/bot/roro/mentions` 는 소셜봇 roro가 트리거(멘션으로 소셜봇 roro를 부르는 경우)에 반응하여 답글을 제공한다. 
- `/api/v1/bot/roro/chats`는 소셜봇 roro가 트리거(소셜봇 roro에게 dm을 보냈을 경우)에 반응하여 채팅 답변을 제공한다.

### 2. API 호출/응답 예시
`POST /api/v1/summaries` 호출 시 
> 입력 예시
> ```json
> {
>    "url": "https://www.youtube.com/watch?v=fnCY6ysVkAg"
> }
> ```
> 입력 설명
> - url `string` : 사용자가 게시글에 첨부한 유투브 링크를 나타내는 문자열
>
> 응답 예시
>
>`201`
> ```json
> {
>      "message": "success",
>      "data": {
>        "summary": "• 서울대 교수회가 중고교 통합과 수능 중복 응시를 포함한 교육 개혁안을 발표했습니다.\n• 중등학교 6년제로 학재를 통합하고 초등 6년 과정은 소양 교육, 중등 6년 과정은 기초 교육 및 적성 탐색에 중점을 둬야 한다고 제안했습니다.\n• 학생 선택권을 보장하기 위해 수능 시험을 연간 세 차례 실시하고 최고 점수나 평균 점수를 입시에 반영하는 방안을 제시했습니다。",
>      }
> }
> ```
>`400`
>```json
> {
>      "message": "Invalid YouTube URL format",
>      "data": null
> }
> ```
>```json
> {
>      "message": "Failed to extract transcript: No transcript found",
>      "data": null
> }
> ```
>```json
> {
>      "message": "Failed to extract transcript: No transcript available in supported languages (ko, en)",
>      "data": null
> }
> ```
>```json
> {
>      "message": "Failed to extract transcript: Video is private",
>      "data": null
> }
> ```
>```json
> {
>      "message": "Failed to extract transcript: Video does not exist",
>      "data": null
> }
> ```
>`500`
>```json
> {
>      "message": "internal_server_error",
>      "data": null
> }
>```
>```json
> {
>      "message": "Failed to generate summary: Model error",
>      "data": null
> }
>```
> 응답 설명
> - message `string` : 요청의 상태를 나타내는 문자열
>   - 201:
>     - "success": 성공
>   - 400:
>     - "Invalid YouTube URL format": 잘못된 URL 형식
>     - "Failed to extract transcript: No transcript found": 자막 추출 실패
>     - "Failed to extract transcript: No transcript available in supported languages (ko, en)": 자막 언어 지원 안됨
>     - "Failed to extract transcript: Video is private": 비공개 동영상
>     - "Failed to extract transcript: Video does not exist": 존재하지 않는 동영상
>   - 500:
>     - "internal_server_error": 서버 내부 오류 
>     - "Failed to generate summary: Model error": 요약 생성 실패
> - data `object`: 실제 응답 데이터를 포함하는 객체
>   - 201: 
>     - summary `string` :  요약 내용 반환
>   - 400, 500: 
>     - `null` 반환



`/api/v1/bot/roro/posts` 호출 시 
> 입력 예시
> ```json
> {
>     "posts": [
>         [
>             {
>                 "postId": 1111,
>                 "userId": 1010,
>                 "contents": "이번에 해태제과에서 후렌치파이 시즌 에디션 블루베리를 출시했대용"
>             },
>             {
>                 "postId": 2222,
>                 "userId": 2020,
>                 "contents": "블루베리맛 후렌치파이? 대박"
>             },
>             {
>                 "postId": 3333,
>                 "userId": 3030,
>                 "contents": "1층에서 팔아용"
>             }
>         ],
>         [
>             {
>                 "postId": 1111,
>                 "userId": 1010,
>                 "contents": "이번에 해태제과에서 후렌치파이 시즌 에디션 블루베리를 출시했대용"
>             },
>             {
>                 "postId": 2222,
>                 "userId": 2020,
>                 "contents": "블루베리맛 후렌치파이? 대박"
>             },
>             {
>                 "postId": 3333,
>                 "userId": 3030,
>                 "contents": "1층에서 팔아용"
>             }
>         ],
>         [
>             {
>                 "postId": 1111,
>                 "userId": 1010,
>                 "contents": "이번에 해태제과에서 후렌치파이 시즌 에디션 블루베리를 출시했대용"
>             },
>             {
>                 "postId": 2222,
>                 "userId": 2020,
>                 "contents": "블루베리맛 후렌치파이? 대박"
>             },
>             {
>                 "postId": 3333,
>                 "userId": 3030,
>                 "contents": "1층에서 팔아용"
>             }
>         ],
>         [
>             {
>                 "postId": 1111,
>                 "userId": 1010,
>                 "contents": "이번에 해태제과에서 후렌치파이 시즌 에디션 블루베리를 출시했대용"
>             },
>             {
>                 "postId": 2222,
>                 "userId": 2020,
>                 "contents": "블루베리맛 후렌치파이? 대박"
>             },
>             {
>                 "postId": 3333,
>                 "userId": 3030,
>                 "contents": "1층에서 팔아용"
>             }
>         ],
>         [
>             {
>                 "postId": 1111,
>                 "userId": 1010,
>                 "contents": "이번에 해태제과에서 후렌치파이 시즌 에디션 블루베리를 출시했대용"
>             },
>             {
>                 "postId": 2222,
>                 "userId": 2020,
>                 "contents": "블루베리맛 후렌치파이? 대박"
>             },
>             {
>                 "postId": 3333,
>                 "userId": 3030,
>                 "contents": "1층에서 팔아용"
>             }
>         ]
>     ]
> }
> ```
> 입력 설명
> - posts `array` : 사용자들이 올린 게시글(스레드) 5개 내용을 담은 배열
>   - postId `number` : 게시글 id
>   - userId `number` : 유저의 id
>   - contents `string` : 해당 게시글의 내용
>
> 응답 예시
>
>`201`
> ```json
> {
>   "message": "success",
>   "data": {
>     "botId": "roro",
>     "contents" : "오늘 저녁메뉴 추천받습니다"
>   }
> }
> ```
>`400`
>```json
> {
>   "message": "invalid_request",
>   "data": null
> }
> ```
>`500`
>```json
> {
>   "message": "internal_server_error",
>   "data": null
> }
>```
> 응답 설명
> - message `string` : 요청의 상태를 나타내는 문자열
>   - "success": 성공
>   - "invalid_request": 클라이언트의 잘못된 요청
>   - "internal_server_error": 서버 내부 오류 
> - data: 실제 응답 데이터를 포함하는 객체
>   - 성공 시: 
>     - botId `string` :  답변하는 봇의 아이디
>     - contents `string` : 봇의 답변 내용
>   - 실패 시: null값 반환




`/api/v1/bot/roro/mentions` 호출 시 
> 입력 예시
> ```json
> {
>     "posts" : [
>         {
>             "postId" : 1111,
>             "userId" : 1010,
>             "contents" : "이번에 해태제과에서 후렌치파이 시즌 에디션 블루베리를 출시했는데, 진짜 맛있더라!"
>         },
>         {
>             "postId" : 2222,
>             "userId" : 2020,
>             "contents" : "블루베리맛 후렌치파이? 꿀맛이겠다! 다른 기업과 협업한 건가? 로로도 먹어봤어? @로로"
>         }
>     ]
> }
> ```
> 입력 설명
> - posts `array` : 사용자가 소셜봇을 멘션한 해당 게시글(스레드)의 내용을 담은 배열
>   - postId `number` : 게시글 id
>   - userId `number` : 유저의 id
>   - contents `string` : 해당 게시글의 내용
>
> 응답 예시
>
>`201`
> ```json
> {
>   "message": "success",
>   "data": {
>     "botId": "roro",
>     "contents" : "아직 못먹어봤어요ㅠ"
>   }
> }
> ```
>`400`
>```json
> {
>   "message": "invalid_request",
>   "data": null
> }
> ```
>`500`
>```json
> {
>   "message": "internal_server_error",
>   "data": null
> }
>```
> 응답 설명
> - message `string` : 요청의 상태를 나타내는 문자열
>   - "success": 성공
>   - "invalid_request": 클라이언트의 잘못된 요청
>   - "internal_server_error": 서버 내부 오류 
> - data: 실제 응답 데이터를 포함하는 객체
>   - 성공 시: 
>     - botId `string` :  답변하는 봇의 아이디
>     - contents `string` : 봇의 답변 내용
>   - 실패 시: null값 반환





`/api/v1/bot/roro/chats` 호출 시 
> 입력 예시
> ```json
> {
>   "chatId" : 1001,
>   "userId" : 1010,
>   "contents" : "로로야 나 짱배고파"
> }
> ```
> 입력 설명
> - chatId `number` : 사용자와 소셜봇의 채팅방 id
> - userId `string` : 사용자의 id
> - contents `string` : 유저가 보낸 채팅 내용
>
> 응답 예시
>
>`201`
> ```json
> {
>   "message": "success",
>   "data": {
>     "botId": "roro",
>     "contents" : "오랜만에 채팅하네요, astra.ka! 저도 배고파요ㅠ"
>   }
> }
> ```
>`400`
>```json
> {
>   "message": "invalid_request",
>   "data": null
> }
> ```
>`500`
>```json
> {
>   "message": "internal_server_error",
>   "data": null
> }
>```
> 응답 설명
> - message `string` : 요청의 상태를 나타내는 문자열
>   - "success": 성공
>   - "invalid_request": 클라이언트의 잘못된 요청
>   - "internal_server_error": 서버 내부 오류 
> - data: 실제 응답 데이터를 포함하는 객체
>   - 성공 시: 
>     - botId `string` :  답변하는 봇의 아이디
>     - contents `string` : 봇의 답변 내용
>   - 실패 시: null값 반환
