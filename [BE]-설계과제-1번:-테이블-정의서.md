# [22조] 테이블 정의서

## 가정 상황

카카오 테크 부트캠프가 향후 30년동안 지속되고, 반년마다 150명의 유저가 들어온다고 가정.

**30년뒤 예상 유저수**:  9,000명

**30년뒤 예상 게시물 수**

서비스 개시일마다 유저가 하루에 20개씩 글을 쓴다면 
→ 약 10억 개 (1,001,925,000개)

**30년뒤 예상 채팅수**

서비스 개시일 마다 유저가 하루에 50개씩 채팅을 쓴다면

→ 약 25억 631만 개(2,506,312,500개)

**30년뒤 예상 팔로우수**

유저 한명당 200명을 팔로우한다고 하면 

→ 약 5490만개

위 값을 근거로 키값은 INT unsigned로 key를 설정해도 충분하다고 판단하여,
**대부분의 PK의 타입에 BIGINT를 사용하지 않고 INT undisnged를 사용하기로 결정**

### TIMESTAMP를 채택한 이유

- **로그성 시간 데이터 저장에 적합**
    
    대부분의 시간 컬럼(`created_at`, `updated_at`, `deleted_at` 등)은 시스템 이벤트 기록용으로, 상대 시간이 필요한 로그성 데이터가 적합하다고 판단하였습니다.
    
    ex) 게시글이 24시간 내에 작성된 경우 → `현재 시간` - `created_at` = "3시간 전"으로 표시 가능
    
- **자동 시간 입력 및 업데이트 기능 제공**
    
    `CURRENT_TIMESTAMP`, `ON UPDATE CURRENT_TIMESTAMP` 설정으로 생성·수정 시간을 자동으로 기록할 수 있어 개발과 유지 관리가 효율적입니다.
    
- **저장 공간이 효율적이기 때문**
    
    `DATETIME`(8바이트)보다 `TIMESTAMP`(4바이트)가 더 적은 공간을 차지하여 전체 DB 저장 효율이 향상됩니다.
    

# 회원 도메인

### members 테이블

회원의 기본정보, 역할 등을 저장하는 테이블 입니다

| 이름 | 타입 | 제약 조건 | Nullable | 설명 |
| --- | --- | --- | --- | --- |
| id | INT unsigned | PRIMARY KEY, AUTO_INCREMENT | X | 각 유저에게 부여하는 고유값 |
| role | VARCHAR(20) | Domain
USER, ADMIN, BOT | X | 회원의 역할을 나타내는 컬럼. 역할은 일반유저, 어드민, 봇, 차단된 회원으로 구분
향후 SUPER_ADMIN등의 도메인이 추가될 수 있으므로 길이를 20으로 설정 |
| email | VARCHAR(150) | UNIQUE | X | 회원의 로그인을 위한 이메일 값. 각 회원은 계정당 하나의 이메일로만 가입 가능하므로 UNIQUE로 설정 |
| name | VARCHAR(20) |  | X | 회원의 한국이름.동명이인을 고려하여 UNIQUE제거. 외국인 이름까지 고려하여 넉넉하게 20으로 설정 |
| nickname | VARCHAR(20) |  | X | 회원의 닉네임.동명이인을 고려하여 UNIQUE제거. 영미권이 아닌 이름까지 고려하여 넉넉하게 20으로 설정 |
| password | CHAR(60) |  | X | bycrpt암호화를 통해 60자 고정 예정 |
| class_name | VARCHAR(20) | Domain
PanGyo_1, PanGyo_2, JEJU_1, JEJU_2, JEJU_3 | X | 회원이 수료한, 수강중인 카카오 테크 부트캠프 기수에 대한 정보.
이후 다양한 지역에서 부트캠프가 시행될 수 있고, 기수도 많아질 수 있으니 최대 길이를 20으로 설정 |
| profile_img_url | VARCHAR(512) |  | O | URL의 최대글자는 2083자이지만, S3의 URL의 경우 대부분 512자 내에서 커버 가능하다고 판단 |
| is_banned | BOOLEAN | Domain: TRUE, FALSE
Default Value: FALSE | X | 회원이 차단되있는 상태인지 빠르게 조회하기 위한 비정규화 컬럼. |
| following_count | INT unsigned | Default Value: 0 | X | 회원의 마이페이지에서 팔로잉 수를 빠르게 보여주기 위한 비정규화 컬럼. Redis로 비동기로 갱신 예정 |
| follower_count | INT unsigned | Default Value: 0 | X | 회원의 마이페이지에서 팔로워 수를 빠르게 보여주기 위한 비정규화 컬럼. Redis로 비동기로 갱신 예정 |
| created_at | TIMESTAMP | Default Value:
CURRENT_TIMESTMAP | X | 회원이 계정을 생성한 시각
회원의 데이터 추적 및 디버깅 가능 |
| updated_at | TIMESTMAP | Default Value:
CURRENT_TIMESTMAP | X | 회원이 계정을 생성한 시각
회원의 데이터 추적 및 디버깅 가능 |
| deleted_at | TIMESTMAP |  | O | 회원이 서비스의 회원탈퇴를 한 시각
soft_delete에 사용 예정 |

### 관계도

> 하나의 회원은 여러 개의 알림을 받을 수 있으므로 `notifications`테이블과 연결됩니다.
하나의 회원은 여러 개의 게시글, 답글, 대댓글을 작성할 수 있으므로 각각 `posts`, `comments`, `recomments`테이블과 연결됩니다.
하나의 회원은 게시글, 댓글, 대댓글 마다 여러 개의 좋아요를 누를 수 있으므로 `post_likes`, `comment_likes`, `recomment_likes`테이블과 연결됩니다.
하나의 회원은 다른 유저를 팔로우하거나 팔로우당할 수 있으므로 `follows` 테이블과 연결됩니다.
하나의 회원은 다른 유저와 여러 개의 채팅방을 가질 수 있으므로 `chat_rooms_member`테이블과 연결됩니다.
하나의 회원은 여러 개의 채팅 메시지를 보낼 수 있으므로 `chat_messages`테이블들과 연결됩니다.
하나의 회원은 여러 개의 토큰을 발급받을 수 있으므로 `auth_tokens` 테이블과 연결됩니다.
하나의 회원은 토큰이 블랙리스트로 등록되었을 수도 있으므로 `revoked_refresh_tokens` 테이블과 연결됩니다.
하나의 회원은 다른 회원을 신고하거나, 신고당할 수 있으므로 `member_reports` 테이블과 연결됩니다.
> 

### 인덱싱 전략

1. **idx_email_not_deleted**
    - **인덱스 컬럼:** `(email, deleted_at IS NULL)`
    - **용도**: 로그인 시 이메일로 사용자를 빠르게 조회하고, 탈퇴 회원은 제외할 때 사용
    - **설명**
        
        로그인 시 회원의 이메일로 사용자를 조회할 때, `deleted_at IS NULL`조건이 항상 붙으므로 이 조건을 함께 포함한 복합 인덱스를 설정함.
        
        이를 통해 이메일로 빠르게 조회하면서 탈퇴 회원은 제외할 수 있어, 로그인 속도를 개선하고 불필요한 결과를 미리 필터링할 수 있음.
        
2. **idx_nickname_not_deleted**
    - **인덱스 컬럼**: `(nickname, deleted_at)`
    - **용도**: 닉네임으로 회원을 검색할 때 탈퇴 회원을 제외하고 빠르게 조회하기 위해 사용.
    - **설명**
        
        검색, 멘션, 친구 찾기 등 닉네임 기반 탐색에서 `deleted_at IS NULL` 조건이 붙는 경우가 일반적이므로 복합 인덱스를 구성함.
        
        닉네임 + 탈퇴 여부 조건으로 필터링이 최적화되어 조회 성능이 향상됨.
        
3. **idx_role_not_deleted**
    - **인덱스 컬럼**: `(role, deleted_at)`
    - **용도**: 관리자 페이지 등에서 특정 역할(예: `USER`, `ADMIN`)에 해당하는 회원 목록을 탈퇴 여부와 함께 필터링할 때 사용.
    - **설명**
        
        회원 관리를 위한 필터링 시 `role`과 `deleted_at` 조건이 함께 사용되므로 복합 인덱스로 설정.
        
        역할별 활성 사용자 목록을 빠르게 조회할 수 있어 관리 기능에서 유용함.
        

회원의 가입/탈퇴가 자주일어나지 않으며, 
트래픽이 한번 몰릴 때도 150(기수당 카부캠 학생수)을 넘지 않으므로 
members테이블의 경우 index가 많아져도 괜찮다고 판단

### 인덱스 전략

1. **follow_count:{member_id}**
- **인덱스 키 구조**:
    
    `follower_count:{member_id}`
    
    `=following_count:{member_id}`
    
- **용도**: 유저 마이페이지에서 팔로워 수, 팔로잉 수를 실시간으로 빠르게 조회하기 위함
- **설명**
    
    팔로우/언팔로우 요청이 발생할 때마다 RDB의 `members` 테이블을 직접 갱신하지 않고, Redis에 있는 해당 유저의 팔로워/팔로잉 수 캐시를 먼저 증감 처리.
    이후 비동기 작업을 통해 일정 주기마다 DB의 `follower_count`, `following_count` 컬럼에 반영.
    이를 통해 실시간 UI 반응 속도는 보장하면서도 DB 부하를 최소화. Redis 데이터는 만료 시간을 지정하거나, 주기적으로 DB 값과 동기화하는 방식으로 유지.
    

### follows테이블

회원간의 follow, following관계를 기록하는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLALBLE | 설명 |
| --- | --- | --- | --- | --- |
| id | INT unsigned | PRIMARY KEY, AUTO_INCREMENT | X | 팔로우한 유저, 팔로잉된 유저의 관계를 식별하는 고유값 |
| follower_user_id | INT unsigned | FK | X | 팔로우를 신청한 유저를 나타내는 칼럼. UNIQUE KEY(follower_user_id, folloewing_id)사용 예정 |
| folloewing_id | INT unsinged | FK | X | 팔로우 요청을 받은 유저를 나타내는 칼럼. UNIQUE KEY(follower_user_id, folloewing_id)사용 예정 |
| ~~is_mutual~~
**(삭제 고려중)** | BOOLEAN | Domain: TRUE, FALSE
Default Value: FALSE | X | 사용자간 맞팔로우 여부를 빠르게 조회하기 위해 사용
해당 컬럼을 통해, 맞팔로우 여부를 follows테이블을 self-join해서 확인해야하는 문제를 해결 |
| created_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 팔로우, 팔로우 조회를 팔로우 신청한 시간 순대로 정렬하기 위해 사용 |

각 팔로우, 팔로잉관계의 무결성을 위해 UNIQUE KEY(follower_user_id, folloewing_id)를 두어 겹치는 팔로우 관계가 없도록 하였습니다.

follows테이블의 경우 팔로우시간, 맞팔로우 여부를 기록할 필요가 있고, ORM매핑에 적합도를 판단하여 복합키로 구성하지 않았습니다.

회원의 팔로우 관계 복구, 이력추적 등이 불필요하다고 판단되어 deleted_at컬럼을 제거하고, hard_delete로 구현 예정입니다.

현재 상태는 follows테이블과 members테이블이 N:N관계이므로, 
차후 JPA에서 중간엔티티(ex: FollowRelations)를 두어 @OneToMany양방향 매핑으로 구현 예정입니다.

또한, fetch join을 통해 N+1문제를 보안할 예정입니다.

### `is_mutual` 컬럼을 사용하지 않는 이유

PL이후 고민해 본 결과, 현재 서비스에서는 맞팔 여부가 기능적으로 활용되지 않아.
결과적으로 `is_mutual` 컬럼을 삭제하는게 좋다는 판단을 하게되었습니다.

**현재 `is_mutual` 컬럼이 쓰일 수 있는 기능 후보**

1. 마이페이지에서 팔로워/팔로잉 리스트 보여주기 → (follower_id, following_id 만으로 충분)
2. 게시물 하단에 "팔로우한 사람이 좋아요를 눌렀습니다" 표시 → 단순히 follows 테이블 join으로 판단
3. 추천 알고리즘에서 맞팔 우선 추천 → 구현 예정 없음
4. 알림에서 "맞팔로우가 성사되었습니다!" 알림 → 팔로우 수락 알림만으로 충분
5. 팔로우 버튼을 "맞팔로우" 상태에 따라 스타일 다르게 표시 → 도입 예정 없음

즉, 피드 정렬, 채팅 허용 조건, 추천 시스템 등에서 `is_mutual`을 참조하지 않기 때문에, 실질적으로 데이터 조회나 판단 로직에서 쓰이지 않는 다는 것을 깨달았습니다

서비스 규모, 요청 빈도를 고려하여도 `is_mutual` 컬럼 유지는 성능 대비 효용이 낮은 비효율적 설계라고 판단하여, 최종적으로 `is_mutual` 컬럼은 삭제하는 게 좋다고 판단하였습니다.

### 관계도

> 어떤 회원이 follow요청을 보냈는 지 나타내기 위해, `follow_id`를 통해 members테이블로 부터 id를 참조 받습니다.
회원이 어떤 회원에게 follow요청을 받았는 지 나타내기 위해, `following_id`를 통해 members테이블로 부터 id를 참조받습니다.
> 

### 인덱싱 전략

1. **idx_follower_created_at**
    - **인덱스 컬럼:** `(follower_id, created_at)`
    - **용도:** 회원이 팔로우한 유저 목록을 팔로우한 순서대로 조회할 때 사용
    - **설명:** `WHERE follower_id = ?` 조건과 함께 `ORDER BY created_at ASC` 정렬로 빠르게 접근 가능. 마이페이지에서 팔로잉 목록을 볼 때 성능을 보장
2. **idx_following_id**
    - **인덱스 컬럼:** `(following_id, created_at)`
    - **용도:** 해당 회원을 팔로우한 유저 조회
    - **설명:** `WHERE following_id = ?` 조건과 함께 `ORDER BY created_at ASC` 정렬로 빠르게 접근 가능 마이페이지에서 팔로워 목록 조회 시 활용
3. **idx_follower_following**
    - **인덱스 컬럼:** `(follower_id, following_id)`
    - **용도:** A 유저가 B 유저를 팔로우했는지 여부 빠르게 판단
    - **설명:** 게시글 페이지에서 특정 게시글에 좋아요 누른 유저가 로그인한 유저의 팔로잉 유저인지 확인할 때 활용.
        
        예: `WHERE follower_id = :loginUserId AND following_id IN (게시글에 좋아요 누른 사람들)`
        

### Redis전략

1. **팔로우/언팔로우 반복 요청 캐싱전략**
- **인덱스 키 구조**: `follow_lock:{follower_id}:{following_id}` (Redis Key)
- **용도**: 팔로우/언팔로우 중복 요청 방지 및 비동기 트랜잭션 처리 안정화
- **설명**
    
    빠르게 연속된 팔로우/언팔로우 요청을 제어하기 위해 Redis에 락 키를 설정하여 중복 요청을 방지.
    TTL을 짧게 설정(예: 1초)함으로써 실수로 버튼을 두 번 누르거나 트래픽이 몰릴 때도 DB에 중복 INSERT/DELETE 요청이 발생하지 않도록 제어.
    

### auth_tokens 테이블

취소된 리프레시 토큰을 기록하는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| id | INT unsigned | PRIMARY KEY, AUTO_INCREMENT | X | 토큰 레코드를 식별하기 위한 고유값. 기본키로서 빠른 조회 및 관리 목적 |
| member_id | INT unsigned | FK | X | 해당 토큰을 소유한 회원의 식별자. `members` 테이블의 `id`를 참조 |
| refresh_token_hash | CHAR(43) |  | X | SHA-256을 base64URL로 해싱한 리프레시 토큰 값. 고정 길이로 인덱스 최적화 및 보안 유지 |
| device_id | CHAR(36) |  | X | UUID v4로 생성된 디바이스 고유값. 동일 회원이 여러 기기에서 발급한 토큰을 구분하기 위함 |
| user_agent | VARCHAR(512) |  | X | 브라우저 및 디바이스 환경 정보를 저장. 유저 요청 이력 추적 및 보안 로깅 목적.
웹기반 UA는 100~300자 정도이나, 예외가 있을 수 있으므로 넉넉하게 512로 설정 |
| created_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 토큰이 최초 발급된 시간. 보안 로그 추적 및 만료 계산 기준 |
| updated_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 해당 토큰의 마지막 갱신 시간. 예: 토큰 갱신 요청 시 업데이트됨 |
| expires_at | TIMESTAMP |  | X | 리프레시 토큰의 만료 시각. 서버에서 해당 시각 기준으로 유효성 판단 |

### 인덱싱 전략

1. **idx_member_device**

- **인덱스 컬럼:** `(member_id, device_id)`
- **용도:** 특정 사용자가 특정 디바이스로 발급받은 토큰을 빠르게 찾기 위해 사용
- **설명:**
    
    리프레시 토큰을 사용할 때, 사용자의 `member_id`와 `device_id`로 기존 토큰 유무를 빠르게 확인해야 하므로
    해당 인덱스는 효율적인 토큰 중복 방지 및 갱신 판단에 필요하다고 판단
    

2. **idx_expires_at**

- **인덱스 컬럼:** `(expires_at)`
- **용도:** 만료된 토큰을 주기적으로 정리(Cron 작업)할 때 빠르게 조회하기 위함
- **설명:**
    
    만료된 리프레시 토큰은 주기적으로 `revoked_refresh_tokens`로 이전할 수 있으며, 
    이때 `WHERE expires_at < NOW()` 같은 조건으로 빠르게 스캔하기 위해 인덱싱필요
    

### Reids 전략

❌ **Redis는 사용하지 않음**

`auth_tokens`는 트랜잭션 처리와 영속성, 보안이 중요한 민감 데이터이기 때문에 Redis 캐싱의 이점이 크지 않음.

대부분의 액세스가 로그인 시에만 한정되므로, 캐싱을 하더라도 캐시 적중률이 낮고, 보안 상 해시된 리프레시 토큰 정보를 Redis에 올려두는 건 부적절하다고 판단

### revoked_refresh_tokens 테이블

취소된 리프레시 토큰을 기록하는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| revoked_refresh_token_hash | CHAR(43) | PRIMARY KEY | X | SHA-256을 Base64 URL-safe 형식으로 해싱된 리프레시 토큰 값을 저장
토큰 유출 방지를 위해 평문 저장 없이 해시값만 관리하며, 
동일 토큰의 중복 저장을 방지하기 위해 PK로 설정 |
| member_id | INT unsigned |  | X | 해당 토큰이 어떤 회원에게 발급된 것인지 추적하기 위해 사용
외래키 관계는 맺지 않지만, 보안 로그 또는 분석 용도로 사용됨 |
| revoked_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 토큰이 블랙리스트에 등록된 시각을 기록. 주기적인 만료 정리나 로그 기반 분석 시 활용 |

`member_id`는 어떤 회원의 토큰이었는지 구분하기 위한 용도로만 사용되며, members 테이블과 외래키 제약을 맺지 않습니다.
이는 블랙리스트 조회 시 불필요한 조인을 방지하고 성능을 높이기 위함입니다.

`token_hash`는 `auth_tokens` 테이블의 `refresh_token`과 매칭되지만, 해시값 기반 비교를 사용하므로 외래키 제약을 걸지 않습니다.
 이는 보안성과 유연성을 확보하고, 테이블 간 강한 결합을 피하기 위함입니다.

### 인덱싱 전략

PRIMARY KEY로 생성되는 기본 INDEX만 사용.

추가적인 인덱스 없이도 `WHERE revoked_refresh_token_hash = ?` 형태의 조회가 매우 빠르게 가능하므로, 별도의 INDEX를 두지 않음

### Redis 전략

**❌ Redis는 사용하지 않음**

`revoked_refresh_tokens`는 단일 키 존재 여부만 확인하는 작업으로, DB의 PK 인덱스만으로도 O(logN)으로 충분히 빠름

테이블 크기도 작고, write 빈도도 낮기 때문에 Redis에 올릴 정도로 성능 병목이 발생하지 않음

edis 캐싱 시 일관성 유지(cost), 만료 관리 등으로 오히려  오버헤드가 불필요하게 발생할 수 있음

### reports 테이블

회원의 신고글을 기록하는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| id | INT unsigned | PRIMARY KEY, AUTO_INCREMENT | X | 각 신고 항목을 고유하게 식별하기 위한 고유값. 단순 조회 및 참조를 위해 AUTO_INCREMENT로 관리 |
| post_id | INT unsigned | FK | X | 어떤 게시글이 신고를 당했는 지 식별하기 위한 커럼. `post` 테이블의 `id`를 외래키로 참조 |
| reporter_user_id | INT unsigned | FK | X | 신고를 수행한 회원을 식별하기 위한 컬럼. `members` 테이블의 `id`를 외래키로 참조 |
| reported_id | INT unsigned | FK | X | 신고당한 회원의 정보를 저장하기 위한 컬럼. `members` 테이블의 `id`를 외래키로 참조 |
| admin_id | INT unsigned | FK | O | 신고를 검토하거나 처리한 관리자의 정보를 저장하는 컬럼. 처리되지 않은 상태에서는 NULL이 될 수 있으므로 nullable |
| content | VARCHAR(255) |  | X | 신고 사유나 설명을 담는 컬럼. 기능정의서에는 신고 내용은 200자 제한이지만,
추후 확장 가능성도 있으므로 255자 제한으로 설정. |
| status | VARCHAR(20) | Domain:
PENDING, ACTIONED, DISMISSED | X | 신고 처리 상태를 나타내는 컬럼. 도메인 값으로 고정된 상태를 사용하며, 현재 상태를 쉽게 판단 가능 |
| created_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 신고가 생성된 시각을 기록하는 컬럼. 신고 접수 일시 추적에 사용 |
| handled_at | TIMESTAMP |  | O | 신고가 처리된 시각을 나타냅니다. 아직 처리되지 않은 경우 NULL로 유지. |

### 관계도

> 어떤 게시글이 신고당했는 지 나타내기 위해, `post_id`를 통해 posts 테이블로부터 id를 참조받습니다.
신고를 한 회원의 정보를 나타내기 위해, `reporter_user_id`를 통해 members 테이블로부터 id를 참조받습니다.
신고 당한 회원의 정보를 나나태기 위해, `reported_id`를 통해 members 테이블로부터 id를 참조받습니다.
신고를 처리한 어드민의 정보를 나타내기 위해, `admin_id` 를 통해 members테이블로부터 id를 참조받습니다.
> 

### 인덱싱 전략

1. **idx_reporter_user_id**

- **인덱스 컬럼:** `(reporter_user_id, created_at DESC)`
- **용도:** 사용자가 신고한 목록을 최신순으로 빠르게 조회할 때 사용
- **설명:**
    
    어드민 페이지에서 유저가 올린 신고글을 최신순으로 조회하기 위해 사용
    

### Redis 전략

**❌ Redis는 사용하지 않음**

사용 빈도도 낮고, 신고 건수는 수십 ~ 수백 건 수준이므로 RDB에서 충분히 감당 가능하다고 판단

### kbt_name_list 테이블

카카오 테크부트캠프의 수료생, 수강생인 지 확인할 때 쓰이는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| id | INT unsigned | PRIMARY KEY, AUTO_INCREMENT | X | 각 이름 리스트 항목에 부여되는 고유 식별자. 자동 증가되는 PK로 설정하여 테이블 내 고유성 확보 |
| name | VARCHAR(20) |  | X | 회원의 한국 이름. 동명이인을 고려하여 UNIQUE는 제거했으며, 외국인 이름 포함 가능성을 고려해 길이는 20으로 설정 |
| nickname | VARCHAR(20) |  | X | 회원의 닉네임.동명이인을 고려하여 UNIQUE제거. 영미권이 아닌 이름까지 고려하여 20으로 설정 |
| class_name | VARCHAR(20) |  | X | 해당 이름이 속한 부트캠프 기수(PanGyo_1, JEJU_1 등). 
향후 기수 확장을 고려하여 ENUM이 아닌 문자열로 유연하게 구성 |

카카오 부트캠프 재학생 및 수료생 여부를 판별하기 위한 **유효성 검사용 참조 테이블**입니다.

회원가입 시 이름과 닉네임, 기수를 대조하여 부트캠프 소속 여부를 빠르게 검증하는 데 사용됩니다.

외래키 없이 독립적으로 운용되며, 조회 성능과 유연한 기수 확장을 고려해 설계되었습니다.

### 인덱스 전략

1. **idx_name_class**
- **인덱스 컬럼**: `(name, class_name)`
- **용도**: 회원가입 시 사용자가 입력한 이름과 기수의 유효성 확인
- **설명**:
    
    사용자가 입력한 `name`과 `class_name`을 기준으로 빠르게 조회하여,
    
    해당 사용자가 카카오 부트캠프 소속인지 효율적으로 검증하기 위한 인덱스.
    
    복합 조건 검증이 빠르도록 구성되어 있음.
    
1. **idx_nickname_class**
- **인덱스 컬럼**: `(nickname, class_name)`
- **용도**: 닉네임 기준 유효성 검증
- **설명**:
    
    일부 사용자는 닉네임으로만 등록될 가능성도 있기 때문에,
    
    `nickname`과 `class_name`을 조합해 보조 검증 경로를 제공.
    

### banned_members 테이블

카카오 테크부트캠프의 수료생, 수강생인 지 확인할 때 쓰이는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| id | INT unsigned | PRIMARY KEY, AUTO_INCREMENT | X | 각 이름 리스트 항목에 부여되는 고유 식별자. 자동 증가되는 PK로 설정하여 테이블 내 고유성 확보 |
| members_id | INT unsigned | FK | X | 블랙리스트에 등록된 회원의 ID. `members.id`를 참조 |
| admin_id | INT unsigned | FK | X | 블랙리스트 등록 혹은 해제 처리를 수행한 관리자 ID. `members.id`를 참조하며, 관리 이력 추적을 위함 |
| reason | VARCHAR(255) |  | X | 회원이 블랙리스트에 등록된 사유를 설명. 다양한 케이스를 커버하기 위해 길이를 255로 설정 |
| banned_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 블랙리스트에 등록된 시각. 추후 해제 요청 처리 시 기준 시점으로 활용 |
| released_at | TIMESTAMP |  | O | 블랙리스트에서 해제된 시각. 해제 시 null이 아닌 값으로 갱신됨 |

banned_members 테이블은 서비스 운영 정책을 위반한 사용자 정보를 기록하고 추적하기 위한 보조 테이블입니다.

회원 정보 관리의 책임을 분산시키기 위해 `members` 테이블에는 `is_banned` 플래그만 두고, 추가적인 사유나 처리 내역 등은 별도 테이블로 관리합니다.

이 설계는 로그인 및 일반 회원 조회 시 불필요한 Join을 피하면서도, 필요할 때만 `banned_members`를 조회할 수 있도록 하여 성능과 책임 분리를 동시에 만족하도록 설계하였습니다.

### 관계도

> 차단된 회원의 정보를 나타내기 위해, `member_id`를 통해 members 테이블로부터 id를 참조받습니다.
차단를 처리한 어드민의 정보를 나타내기 위해, `admin_id` 를 통해 members테이블로부터 id를 참조받습니다.
> 

### 인덱스 전략

1. **idx_member_id**
    - **인덱스 컬럼**: `(member_id)`
    - **용도**: 특정 유저가 블랙리스트에 올라간 이력을 빠르게 조회하기 위해 사용.
    - **설명**:
        
        서비스 운영자(관리자)가 특정 유저의 제재 이력을 관리하거나 재검토할 때 빠르게 필터링하기 위한 인덱스.
        
        빈번한 필터 대상이 되는 `member_id`에 대해 단일 인덱스를 설정.
        
2. **idx_created_at**
    - **인덱스 컬럼**: `(created_at DESC)`
    - **용도**: 블랙리스트 이력을 최신순으로 정렬해 볼 때 사용.
    - **설명**:
        
        이력성 데이터이기 때문에 **최근 제재 내역을 우선 조회**하는 것이 일반적.
        
        로그 또는 운영툴 화면에서 타임라인을 제공할 때 유리함.
        

### Redis 전략

❌ **사용하지 않음**.

Redis는 TTL 기반 혹은 빠른 조회가 핵심인데, 해당 데이터는 주로 **운영툴에서만 사용**되며 빈도도 낮음.

정합성이 우선이라 Redis보단 MySQL 기반 유지가 유리함.

### members테이블과 동기화 전략

1. **회원 차단 시 동기화 전략**
    - **동작 시점**: 관리자가 회원을 차단할 때 (`banned_members`에 INSERT 발생 시)
    - **수행 작업**:
        1. `banned_members` 테이블에 차단 기록(`member_id`, `admin_id`, `reason`, `banned_at`)을 INSERT
        2. 동시에 `members` 테이블의 해당 유저의 `is_banned` 값을 `TRUE`로 UPDATE
    - **동기화 방식**:
        - 트랜잭션으로 묶어 **두 작업이 반드시 동시에 성공하거나 동시에 실패하도록 처리**
        - 하나의 서비스 계층 함수에서 둘 다 수행
        - Redis Lock 등으로 **동시 차단 요청 방지**
2. **회원 차단 해제 시 동기화 전략**
    - **동작 시점**: 관리자가 해당 회원의 차단을 해제할 때 (`banned_members`의 `expires_at` 또는 `revoked_at` 업데이트 시)
    - **수행 작업**:
        1. `banned_members` 테이블의 해당 row의 `expires_at`을 현재 시각으로 UPDATE
        2. `members` 테이블의 `is_banned` 값을 `FALSE`로 변경
    - **동기화 방식**:
        - 마찬가지로 트랜잭션으로 묶어 **원자적 처리**
        - `UPDATE banned_members SET expires_at = NOW()` 이후, `UPDATE members SET is_banned = FALSE`를 한 서비스 함수 내에서 처리

# 게시글 도메인

### posts 테이블

회원이 작성한 게시글을 기록하는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| id | INT unsigned | PRIMARY KEY, AUTO_INCREMENT | X | 각 게시글의 고유 식별자. |
| member_id | INT unsigned | FK | X | 게시글을 작성한 회원을 나타내며, `members` 테이블의 `id`를 참조. |
| board_type | VARCHAR(20) | Domain:
ALL, PANGYO_1, PANGYO_2, JEJU_1, JEJU_2, JEJU_3 | 
X | 게시글이 등록된 게시판의 종류를 나타냅니다. 다양한 게시판 필터링을 위해 ENUM 대신 문자열로 관리 |
| content | VARCHAR(3000) |  | O | 게시글의 본문 내용입니다. 게시글 길이에 유연하게 대응하기 위해 3000자로 설정했습니다. |
| youtube_url | VARCHAR(512) |  | O | 게시글에 첨부된 유튜브 영상의 URL입니다. 대부분의 URL이 512자 이하이므로 공간 효율성을 고려해 설정했습니다. |
| youtube_summary | VARCHAR(255) |  | O | AI 기반 요약 기능을 통해 생성된 유튜브 영상의 요약 문구입니다. 요약은 짧은 문장이므로 255자로 제한했습니다 |
| like_count | INT unsigned |  Domain: 0  | X | 해당 게시글에 눌린 좋아요 수를 저장한 비정규화 컬럼입니다. 빠른 조회 성능을 위해 Redis와 비동기로 연계해 관리됩니다. |
| comment_count | INT unsigned |  Domain: 0  | X | 해당 게시글에 달린 댓글 수를 저장한 비정규화 컬럼입니다. 실시간 집계보다 빠른 응답 속도 확보를 위한 설계입니다. |
| created_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 게시글이 처음 생성된 시간을 나타냅니다. 콘텐츠 정렬과 분석 기준으로 활용 |
| updated_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 게시글이 수정된 시간을 나타냅니다. 콘텐츠 변경 추적으로 활용 |
| deleted_at | TIMESTAMP |  | O | 게시글의 삭제 요청 시각. Soft Delete 전략을 통해 데이터 복구 가능성과 정합성을 확보 |

### 관계도

> 한 게시글은 여러 댓글을 가질 수 있으므로 `comments`테이블과 연결됩니다.
> 
> 
> 한 게시글은 여러 좋아요를 받을 수 있으므로 `post_likes`테이블과 연결됩니다.
> 
> 한 게시글은 여러 이미지를 포함할 수 있으므로 `post_Imgs`테이블과 연결됩니다.
> 

### 인덱싱 전략

1. **idx_member_board_deleted_created**
    - **인덱스 컬럼**: `(member_id, board_type, deleted_at, created_at DESC)`
    - **용도**: 타 유저의 마이페이지에서 **삭제되지 않은 특정 게시판 게시글을 최신순**으로 빠르게 조회할 때 사용
    - **설명**
        
        유저 마이페이지 진입 시 `WHERE member_id = ? AND board_type = ? AND deleted_at IS NULL ORDER BY created_at DESC` 조건으로
        
        게시글을 조회하게 되며, 이 인덱스를 활용하여 필터링 + 정렬을 동시에 최적화함.
        
        삭제된 게시글은 제외된 상태로 바로 정렬된 결과를 조회할 수 있음.
        
2. **idx_board_deleted_created**
    - **인덱스 컬럼**: `(board_type, deleted_at, created_at DESC, id DESC)`
    - **용도**: 게시판(통합, 판교 1기 등)에서 **삭제되지 않은 최신 게시글 목록을 빠르게 조회**할 때 사용.
    - **설명**
        
        메인 게시판이나 특정 기수별 게시판 화면에서 `WHERE board_type = ? AND deleted_at IS NULL ORDER BY created_at DESC`
        
        조건을 활용할 때 이 인덱스를 사용하여 빠른 정렬 및 페이지네이션이 가능함.
        
        삭제된 글을 필터링하는 조건까지 커버하므로 쿼리 성능을 높이는 데 매우 유리함.
        

### Redis 전략

1. **like_count 캐싱 전략**
- **Key 구조**: `post_like_count:{post_id}`
- **값(value)**: 해당 게시글의 좋아요 수 (`INT`)
- **만료 설정**: 없음 (지속적으로 업데이트됨)
- **설명**:
    
    게시글 상세 조회 또는 목록 출력 시 좋아요 수를 빠르게 제공하기 위해 Redis에 별도로 캐싱.
    
    사용자가 좋아요/취소를 누를 때마다 Redis에서 count를 즉시 증감하고, 일정 주기 또는 트래픽 여유 시간에 MySQL의 `posts.like_count`와 동기화 예정
    
1. **comment_count 캐싱 전략**
- **Key 구조**: `post_comment_count:{post_id}`
- **값(value)**: 해당 게시글의 댓글 수 (`INT`)
- **만료 설정**: 없음
- **설명**:
    
    댓글이 작성되거나 삭제될 때마다 Redis의 카운트를 증감시키고, 주기적으로 MySQL에 반영.
    
    이를 통해 댓글 수를 매번 조인 없이 빠르게 조회 가능하며, 피드나 마이페이지 렌더링 성능 향상
    

### comments테이블

게시글에 달린 댓글을 기록하는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| id | INT unsigned | PRIMARY KEY, AUTO_INCREMENT | X | 각 댓글에 부여되는 고유한 ID 값. 기본키로 사용하여 빠른 식별 및 조회가 가능 |
| post_id | INT unsigned | FK | X | 해당 댓글이 작성된 게시글을 나타내는 외래키. posts 테이블의 id를 참조 |
| member_id | INT unsigned | FK | X | 댓글을 작성한 회원의 id를 나타내며, members 테이블의 id를 참조 |
| content | VARCHAR(3000) |  | X | 댓글의 텍스트 본문. 기능 정의서상 2000자지만 확장성을 고려해 최대 3000자로 설정  |
| like_count | INT unsigned |  Domain: 0  | X | 해당 댓글에 눌린 좋아요 수. Redis 캐싱과 함께 활용되어 빠른 피드백 제공 가능 |
| recomment_count | INT unsigned |  Domain: 0  | X | 해당 댓글에 달린 대댓글(답글의 답글) 수. 리스트 렌더링 시 성능 향상을 위해 캐싱 목적의 비정규화 컬럼 |
| created_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 댓글이 처음 작성된 시간. 최신순 정렬 등에 사용 |
| updated_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 댓글이 마지막으로 수정된 시간. 추후 수정 이력 추적에 사용 |
| deleted_at | TIMESTAMP |  | O | 댓글의 soft delete 처리를 위한 컬럼. 완전 삭제가 아닌 UI에서만 숨기는 방식 구현을 위해 필요 |

### 관계도

> 한 댓글은 여러 대댓글을 가질 수 있으므로 `recomments` 테이블과 연결됩니다.
> 
> 
> 한 댓글은 여러 좋아요를 받을 수 있으므로 `comment_ikes` 테이블과 연결됩니다.
> 
> 댓글을 작성한 회원 정보를 나타내기 위해, `members_id`를 통해 members 테이블로부터 id를 참조받습니다.
> 

### 인덱싱 전략

1.  **idx_post_created_not_deleted**
    - **인덱스 컬럼**: `(post_id, created_at DESC)`
    - **조건**: `deleted_at IS NULL`
    - **용도**: 게시글 상세 페이지에서 삭제되지 않은 댓글을 최신순으로 조회할 때 사용
    - **설명**
        
        댓글 목록에서 이미 삭제된 댓글은 보여줄 필요가 없으므로, `deleted_at IS NULL` 조건을 포함한 인덱스를 구성하여 불필요한 스캔을 방지합니다.
        
        이 인덱스를 활용하면 `WHERE post_id = ? AND deleted_at IS NULL ORDER BY created_at DESC` 쿼리가 매우 빠르게 실행됩니다.
        
2.  **idx_member_created_not_deleted**
    - **인덱스 컬럼**: `(member_id, created_at DESC)`
    - **조건**: `deleted_at IS NULL`
    - **용도**: 마이페이지 등에서 삭제되지 않은 유저의 댓글을 최신순으로 조회할 때 사용
    - **설명**
        
        마이페이지에서 사용자의 활동 내역 중 삭제되지 않은 댓글만 보여줄 경우, 이 인덱스를 통해 빠르게 필터링 및 정렬이 가능합니다.
        
        `WHERE member_id = ? AND deleted_at IS NULL ORDER BY created_at DESC` 조건 최적화에 사용됩니다.
        

### Redis 전략

1. **like_count 캐싱 전략**
- **Key 구조**: `comment_like_count:{comment_id}`
- **값(value)**: 해당 게시글의 좋아요 수 (`INT`)
- **만료 설정**: 없음 (지속적으로 업데이트됨)
- **설명**:
    
    게시글 상세 조회 출력 시 좋아요 수를 빠르게 제공하기 위해 Redis에 별도로 캐싱.
    
    사용자가 좋아요/취소를 누를 때마다 Redis에서 count를 즉시 증감하고, 일정 주기 또는 트래픽 여유 시간에 MySQL의 `comment.like_count`와 동기화 예정
    
1. **recomment_count 캐싱 전략**
- **Key 구조**: `comment_recomment_count:{comment_id}`
- **값(value)**: 해당 게시글의 댓글 수 (`INT`)
- **만료 설정**: 없음
- **설명**:
    
    대댓글이 작성되거나 삭제될 때마다 Redis의 카운트를 증감시키고, 주기적으로 MySQL에 반영.
    
    이를 통해 댓글 수를 매번 조인 없이 빠르게 조회 가능하며, 피드나 마이페이지 렌더링 성능 향상
    

### recomments 테이블

댓글에 달린 대댓글을 기록하는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| id | INT unsigned | PRIMARY KEY, AUTO_INCREMENT | X | 각 대댓글에 부여되는 고유 식별자. AUTO_INCREMENT를 통해 중복 없이 생성됨 |
| comment_id | INT unsigned | FK | X | 대댓글이 어떤 댓글에 대한 것인지 명확히 연결하기 위해 사용. `comments` 테이블의 `id`를 참조 |
| member_id | INT unsigned | FK | X | 대댓글을 작성한 유저를 명확히 구분하기 위해 사용. `members` 테이블의 `id`를 참조. |
| content | VARCHAR(3000) |  | X | 대댓글의 텍스트 내용을 저장. 일반적인 의견 표현을 충분히 담을 수 있도록 3000자로 설정합니다. |
| like_count | INT unsigned |  Domain: 0  | X | 대댓글에 눌린 좋아요 수를 저장. 빈번한 집계 연산을 피하고, 성능 향상을 위해 비정규화하여 관리합니다 |
| created_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 댓글이 처음 작성된 시간. 최신순 정렬에 사용 |
| updated_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 대댓글의 최종 수정 시간을 기록합니다. 추후 수정 이력 추적에 사용 |
| deleted_at | TIMESTAMP |  | O | 소프트 딜리트를 구현하기 위한 컬럼. 삭제된 대댓글은 `NULL`이 아닌 값으로 표시되어 숨김 처리 |

### 관계도

> 한 대댓글은 여러 좋아요를 받을 수 있으므로 대댓글 좋아요(RecommentLike) 테이블과 연결됩니다.
> 
> 
> 대댓글을 작성한 회원 정보를 나타내기 위해, `members_id`를 통해 members 테이블로부터 id를 참조받습니다.
> 

### 인덱싱 전략

1. **idx_comment_created_not_deleted**
    - **인덱스 컬럼**: `(comment_id, created_at DESC)`
    - **용도**: 특정 댓글에 작성된 대댓글을 최신순으로 빠르게 조회할 때 사용.
    - **설명**:
        
        댓글 상세 페이지에서 대댓글을 최신순으로 정렬하여 출력하기 위해 사용됩니다.
        
        `comment_id`로 필터링한 후 `created_at`으로 정렬하며, `deleted_at IS NULL` 조건을 함께 사용해 **삭제되지 않은 데이터만 조회**할 수 있도록 최적화된 인덱스입니다.
        
2. **idx_member_created_not_deleted**
    - **인덱스 컬럼**: `(member_id, created_at DESC)`
    - **용도**: 마이페이지에서 해당 유저가 작성한 대댓글을 시간순으로 조회할 때 사용.
    - **설명**:
        
        유저 기반 대댓글 내역을 정렬된 상태로 빠르게 조회하기 위한 인덱스입니다.
        
        `deleted_at` 조건을 함께 적용하여, 탈퇴 혹은 삭제된 대댓글을 제외한 리스트만 필터링합니다.
        

### Redis 전략

1. **like_count 캐싱 전략**
- **Key 구조**: `recomment_like_count:{recomment_id}`
- **값(value)**: 해당 게시글의 좋아요 수 (`INT`)
- **만료 설정**: 없음 (지속적으로 업데이트됨)
- **설명**:
    
    게시글 상세 조회 출력 시 좋아요 수를 빠르게 제공하기 위해 Redis에 별도로 캐싱.
    
    사용자가 좋아요/취소를 누를 때마다 Redis에서 count를 즉시 증감하고, 일정 주기 또는 트래픽 여유 시간에 MySQL의 `recomment.like_count`와 동기화 예정
    

### post_imgs테이블

게시글에 첨부된 이미지 url을 기록하는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| id | INT unsigned | PRIMARY KEY, AUTO_INCREMENT | X | 각 이미지에 부여되는 고유 식별자. 이미지 관리와 추적을 위해 사용됨 |
| post_id | INT unsigned | FK | X | 이미지가 속한 게시글의 ID를 나타내는 컬럼. 게시글-이미지 간 1:N 관계를 위한 외래키 |
| sort_index | TINYINT unsigned |  | X | 한 게시글에 여러 이미지가 있을 경우, 이미지의 노출 순서를 지정하기 위해 사용됨. |
| img_url | VARCHAR(512) |  | X | 이미지의 실제 URL을 저장. URL의 최대글자는 2083자이지만, S3의 URL의 경우 대부분 512자 내에서 커버 가능하다고 판단 |
| created_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 이미지가 게시글에 첨부된 시각입니다. 정렬 및 시간 기반 필터링에 사용됩니다. |
| updated_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 이미지가 수정된 시각입니다. 이미지 URL 변경 등 히스토리 관리에 유용합니다. |

`post_imgs` 테이블은 게시글 이미지 첨부 기능의 유연한 확장을 고려하여 별도로 분리된 테이블로 설계되었습니다.

기능 정의서상으론 게시글당 하나의 이미지만 첨부 가능하지만, 향후 다중 이미지 첨부 기능 도입을 대비하여 1:N 구조가 가능하도록 분리형 테이블로 구성하였습니다.

이미지를 게시글의 서브 데이터로 간주하되, 이미지마다 고유 URL, 정렬 순서(sort_index), 메타 정보(좋아요 수 등)를 관리할 수 있도록 ****확장성과 독립성을 확보하였습니다.

`deleted_at` 컬럼이 없는 이유는, 게시글 삭제 시 관련 이미지도 함께 제거되므로 이미지 자체에 소프트 딜리트 관리가 불필요하다고 판단하였습니다.

### 관계도

> 사진이 어떤 게시글에 작성되었는 지를 나타내기 위해, `posts_id`를 통해 posts테이블로부터 id참조를 받습니다
> 

### 인덱싱 전략

1. **idx_post_sort**
    - **인덱스 컬럼:** `(post_id, sort_index)`
    - **용도:** 하나의 게시글에 첨부된 이미지를 **지정된 순서대로 정렬하여 조회**할 때 사용.
    - **설명**
        
        여러 이미지를 첨부할 경우, 이미지 정렬 순서(`sort_index`)를 기준으로 빠르게 정렬하여 클라이언트에 표시할 수 있도록 최적화
        
        `post_id`로 먼저 필터링한 후, `sort_index`로 정렬하므로 복합 인덱스 사용이 적절하다고 판단
        

### Redis 전략

❌ **사용하지 않음**

이미지 정보는 변경 빈도가 낮고 조회 빈도도 낮은 정적 데이터에 가깝기 때문에, Redis와 같은 인메모리 캐시를 사용하는 것은 비효율적이라고 판단

# 좋아요 도메인

### posts_likes 테이블

게시글에 눌린 좋아요의 정보를 기록하는 테이블입니다.

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| member_id | INT unsigned | FK | X | 좋아요를 누른 회원의 ID. `members` 테이블의 `id`를 참조하며, 
하나의 회원은 하나의 게시물에 한 번만 좋아요를 누를 수 있도록 `post_id`와 함께 복합 PK로 설정. |
| post_id | INT unsigned | FK | X | 좋아요가 눌린 게시물의 ID. `posts` 테이블의 `id`를 참조하며, `member_id`와 함께 복합 PK로 설정해 중복 좋아요를 방지 |

### 관계도

> 좋아요를 누른 회원의 정보를 저장하기 위해, `member_id`를 통해 members 테이블로부터 id를 참조받습니다.
어떤 게시글에 좋아요를 눌렀는지 나타내기 위해, `post_id`를 통해 posts 테이블로부터 id를 참조받습니다.
> 

### comments_likes 테이블

댓글에 눌린 좋아요의 정보를 기록하는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| member_id | INT unsigned | FK | X | 좋아요를 누른 회원의 ID. `members` 테이블의 `id`를 참조하며, 
하나의 회원은 하나의 게시물에 한 번만 좋아요를 누를 수 있도록 `comment_id`와 함께 복합 PK로 설정. |
| comment_id | INT unsigned | FK | X | 좋아요가 눌린 댓글의 ID. `comments` 테이블의 `id`를 참조하며, `member_id`와 함께 복합 PK로 설정해 중복 좋아요를 방지 |

### 관계도

> 좋아요를 누른 회원의 정보를 저장하기 위해, `member_id`를 통해 members 테이블로부터 id를 참조받습니다.
어떤 댓글에 좋아요를 눌렀는지 나타내기 위해, `comments_id`를 통해 comments 테이블로부터 id를 참조받습니다.
> 

### recomments_likes 테이블

대댓글에 눌린 좋아요의 정보를 기록하는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| member_id | INT unsigned | FK | X | 좋아요를 누른 회원의 ID. `members` 테이블의 `id`를 참조하며, 
하나의 회원은 하나의 게시물에 한 번만 좋아요를 누를 수 있도록 `recomment_id`와 함께 복합 PK로 설정. |
| recomment_id | INT unsigned | FK | X | 좋아요가 눌린 댓글의 ID. `recomments` 테이블의 `id`를 참조하며, `member_id`와 함께 복합 PK로 설정해 중복 좋아요를 방지 |

### 관계도

> 좋아요를 누른 회원의 정보를 저장하기 위해, `member_id`를 통해 members 테이블로부터 id를 참조받습니다.
어떤 대댓글에 좋아요를 눌렀는지 나타내기 위해, `recomment_id`를 통해 comments 테이블로부터 id를 참조받습니다.
> 

### 좋아요 테이블을 복합키를 선정한 이유

말씀하신 우아한 형제들에서 작성한 복합키를 지양하는 이유를 찾을 수 없어,
해외 컬럼의 내용을 기반으로 복합키에 대한 단점을 정리하였습니다.

[7 reasons not to use composite keys](https://medium.com/@pablodalloglio/7-reasons-not-to-use-composite-keys-1d5efd5ec2e5)

- 해당 컬럼의 요약본
    1. 📁 데이터 영속성(Persistence) 구현이 간단하다
    🔹 이유
    단일 기본키는 Active Record 같은 패턴과 잘 맞음. 객체와 DB 레코드 간 매핑이 쉬움.
        
        🔹 근거
        객체를 메모리에 로드하거나 저장할 때, 단 하나의 ID 필드만 있으면 됨.
        
        반면 복합키는 여러 필드를 조합해야 하므로 매핑, 쿼리 작성, 코드 유지보수가 복잡해짐.
        
        Identity Field 패턴도 단일키에 최적화되어 있음.
        
    2. 💾 객체 캐싱(Object Cache)이 쉬워짐
    🔹 이유
    단일 키는 캐시 저장 및 조회에 적합함.
        
        🔹 근거
        Identity Map 패턴(객체 1회 로딩 후 메모리 맵에 저장) 사용이 쉬움.
        
        예: APC, Redis 같은 캐시 시스템은 키-값 구조로 작동 → 단일키가 캐시 키로 적합.
        
        복합키는 여러 필드를 조합해야 하므로 캐시 키 설계가 번거롭고 오류 가능성 증가.
        
    3. 🧾 등록 및 유지보수 작업이 간편하다
    🔹 이유
    폼 저장 로직이나 콘솔 작업, URL 라우팅이 단순해짐.
        
        🔹 근거
        object.id가 존재하면 UPDATE, 없으면 INSERT 방식이 가능함.
        
        datagrid나 UI에서 단일 키만 URL에 붙이면 됨 (/contract/1)
        
        복합키는 여러 필드 전송 및 조건 비교가 필요하고, UPDATE/DELETE 시에도 번거로움.
        
        select box (combo box) 구현 시 key-value 구조에 단일 키가 유리함.
        
    4. 🧱 테이블 구조가 단순해지고 필드가 덜 늘어남
    🔹 이유
    외래키(foreign key)가 1개만 있으면 됨.
        
        🔹 근거
        복합키는 참조할 때 외래키가 2개, 3개, 심하면 그 이상으로 늘어남.
        
        예: enroll 테이블을 참조하는 grades 테이블에 외래키 3개 추가해야 할 수도 있음.
        
        구조가 복잡해지고 join이 많아지며, 디버깅이나 유지보수가 어려워짐.
        
    5. 🔗 JOIN 쿼리가 간단해지고 성능도 좋아짐
    🔹 이유
    JOIN 시 조건절이 짧고 단순함.
        
        🔹 근거
        단일키는 WHERE [contract.id](http://contract.id/) = enroll.contract_id처럼 하나의 조건이면 충분.
        
        복합키는 person_id, course_id, class_id 등 여러 필드를 모두 비교해야 함.
        
        인덱스도 더 복잡해지며 성능에 영향.
        
    6. 📝 로그 및 변경 이력(Change Logs) 처리 구조가 단순함
    🔹 이유
    모든 변경 로그에 대해 공통된 구조를 유지할 수 있음.
        
        🔹 근거
        단일 키 사용 시, 로그 테이블은 record_id, column, old_value, new_value 같은 간단한 구조 가능.
        
        복합키는 식별자 컬럼이 여러 개 → 로그 테이블마다 다르게 설계하거나, 복잡한 문자열로 합쳐야 함.
        
        특정 레코드의 로그 검색도 어려워짐.
        
    7. 🌐 REST API 설계가 직관적이고 표준에 부합
    🔹 이유
    대부분의 REST API는 단일 자원 식별자(ID)를 기준으로 작동.
        
        🔹 근거
        단일 키: GET /contract/1 같은 형태로 직관적임.
        
        복합키: GET /contract?person_id=1&course_id=5처럼 복잡해짐.
        
        RESTful 설계 원칙과 동떨어짐. 다른 시스템과 연동 시 문제 발생 가능.
        
        리소스 간 결합도도 높아지고, 클라이언트 구현도 복잡해짐.
        

### 그럼에도 복합키 기반의 테이블로 좋아요를 구현한 이유

1. **비즈니스 규칙 자체가 복합키에 맞춰져 있음**
    
    하나의 유저가 **같은 게시물(Post, Comment, Recomment)에 두 번 이상 좋아요를 누를 수 없음**.
    
    `(member_id, target_id)` 조합만으로 **좋아요의 고유성**을 만족시키므로, 단일키보다 복합키가 비즈니스 모델에 더 적합하다고 판단하였습니다.
    
2. **좋아요 테이블은 CRUD보다는 INSERT/DELETE가 중심**
    
    좋아요는 한 번 누르고 취소하거나 다시 누르는 구조이기 때문에,
    
    변경 로그, 캐싱, object 매핑이 복잡하게 발생하지 않으므로, 복합키를 사용했을 때의 단점이 드러나지 않을 것이라고 판단하였습니다
    
3. **좋아요를 참조하는 테이블이 없으며, 추후에도 없을 예정임**
    
    복합키를 사용한다면 추후 복합키를 참조해야하는 일이 있을 때 확장성 측면에 문제가 되지만,
    좋아요는 단순 삽입/삭제용으로 사용하며 앞으로 좋아요를 기반으로한 게시물 추천기능 예정도 없기에 단순한 형태의 복합키 테이블이 최적이라고 판단하였습니다.
    

### 좋아요 테이블에 복합키외의 칼럼이 없는 이유

칼럼이 많으면 장기적으로 보았을 때 좋아요 기반을 통한 게시글 추천 기능을 구현할 수 있겠지만,
장기적으로 보았을 때도 해당 기능은 도입할 가능성이 없어 성능을 우선으로 간략하게 구성하였습니다.

좋아요 수는 posts테이블에 비정규화 컬럼을 또는 Redis로 집계 처리하여 성능을 높일 수 있다고 판단하여, 
최종적으로 회원id와 게시글id로만 구성된 심플한 테이블로 구성하였습니다

### 인덱스 전략(통합)

1. **idx_member_id**

인덱스 컬럼: (member_id)

용도: 마이페이지에서 특정 유저가 누른 좋아요 리스트를 빠르게 조회할 때 사용.

설명

유저의 마이페이지 진입 시, 자신이 좋아요를 누른 게시글/댓글/대댓글을 효율적으로 조회하기 위해 구성.

단일 컬럼 필터링(member_id)에 최적화되어 있으며, 정렬 없이도 빠르게 좋아요 목록을 확인할 수 있도록 설계됨.

### Redis전략

❌ **사용하지 않음**

좋아요의 삽입/삭제 성능은 분리형 테이블을 통해 확보하였으며,
좋아요 수 집계의 경우 Redis와 `posts` 테이블의 likes_count를 두어 관리할 예정이므로
좋아요 테이블에 별도의 redis도입은 없습니다.

# 채팅 도메인

채팅의 경우 채팅수 확장, 채팅 조회 성능을 고려하여 고도화 진행시 NoSQL로 확장할 예정입니다

### chat_rooms 테이블

채팅방의 정보와 회원간 주고받은 마지막 메세지의 정보가 기록되는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| id | INT unsigned | PRIMARY KEY, AUTO_INCREMENT | X | 채팅방 고유 ID. 각 채팅방을 유일하게 식별하기 위해 자동 증가값을 부여함. |
| last_message_id | INT unsigned |  | O | 해당 채팅방에서 마지막으로 전송된 메시지의 ID. `chat_messages` 테이블을 참조하며, 
채팅방 목록에서 최근 메시지 내용을 빠르게 조회하기 위해 사용됨. |
| last_message_at | TIMESTAMP |  | O | 채팅방에서 가장 최근 메시지가 도착한 시간. 채팅방 정렬 시 최신순으로 빠르게 정렬하기 위한 용도로 사용됨. |
| created_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 동일한 `last_message_at` 값을 가진 채팅방들이 생겼을 때, 정렬이 랜덤이 아닌 채팅방 생성 순서대로 고정되게 하기 위해 사용 |

### 관계도

> 하나의 채팅방은 여러 메시지를 가질 수 있으므로 `chat_messages`테이블과 연결됩니다.
> 
> 
> 하나의 채팅방에는 여러 명의 유저가 참여할 수 있으므로 `chat_room_members`테이블과 연결됩니다.
> 

### 인덱싱 전략

1. **idx_last_msg_created**
    - **인덱스 컬럼**: `(last_message_at DESC, created_at ASC)`
    - **용도**: 유저가 참여 중인 여러 채팅방을 최근 메시지가 온 순서대로, 그리고 동일 시간일 경우 생성 순서대로 정렬할 때 사용.
    - **설명**
        
        `last_message_at` 기준으로 채팅방 목록을 내림차순 정렬하여 최신 채팅방을 위로 올리고, 
        같은 시간대의 채팅방이 있다면 `created_at`을 기준으로 오래된 순서대로 정렬하여 일관성 있는 정렬 결과를 제공
        

### Redis 전략

1. **채팅방 정렬용 최신 메시지 시간 캐싱 전략**

- **Key 구조**: `chatroom_last_active:{chat_room_id}`
- **값(value)**: 마지막 메시지 시간 (`TIMESTAMP`)
- **만료 설정**: 없음 (채팅이 오갈 때마다 즉시 갱신됨)
- **설명**:
    
    유저가 참여한 채팅방을 **최신 메시지가 온 순서대로 정렬**하여 UI에 빠르게 보여주기 위해 사용.
    
    DB를 통해 `last_message_at`을 반복 조회하는 비용을 줄이기 위해 Redis에 최신 시간 캐싱.
    
    메시지 수신 시마다 Redis 값을 갱신하고, 주기적으로 DB의 `chat_rooms.last_message_at`와 동기화할 예정.
    

### chat_room_members 테이블

채팅방과 채팅방에 속한 유저를 1:N관계로 만들어 주는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| member_id | INT unsigned | FK | X | 채팅방에 참여한 회원의 ID. `members.id`를 참조하는 외래키입니다. |
| chat_room_id | INT unsigned | FK | X | 유저가 참여한 채팅방의 ID. `chat_rooms.id`를 참조하는 외래키입니다. |

`chat_room_members`테이블은 회원(`members`)과 채팅방(`chat_rooms`) 간의 다대다(N:N) 관계를 관리하기 위한 중간 테이블입니다.

ORM(JPA 등) 구조상 다대다 매핑은 곧바로 사용할 경우 성능 저하 및 N+1 문제 발생 소지가 있어, 이를 방지하고 명시적인 매핑을 위해 별도 테이블로 분리하여 설계하였습니다.

### 관계도

> 어떤 유저가 어떤 채팅방에 참여했는지 나타내기 위해, `chat_room_id`를 통해 chat_rooms 테이블로부터 id를 참조받습니다.
> 
> 
> 해당 참여 유저가 누구인지를 나타내기 위해, `member_id`를 통해 members 테이블로부터 id를 참조받습니다.
> 

### 인덱싱 전략

1. **idx_member_id**
    - **인덱스 컬럼**: `(member_id)`
    - **용도**: 특정 유저가 참여 중인 채팅방들을 빠르게 조회할 때 사용.
    - **설명**
        
        유저가 로그인하거나, 마이페이지에서 자신의 채팅방 목록을 불러올 때 활용됨.
        
        현재는 1:1 채팅만 지원하므로, 유저 기준의 인덱싱만으로 충분하며 복잡한 Join이나 정렬이 필요 없음.
        

### Redis 전략

❌ **사용하지 않음**

1:1 채팅 특성상 유저당 채팅방 수가 적고, `member_id` 인덱스를 통해 RDB 쿼리로도 충분히 빠른 응답이 가능하다고 판단

성능 병목이 확인되거나 단체 채팅, 비동기 알림 기능 등이 추가되는 시점에 도입 고려.

### chat_messages 테이블

회원간 주고받은 채팅에 관한 정보를 기록하는 테이블 입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| id | INT unsigned | PRIMARY KEY, AUTO_INCREMENT | X | 각 메시지에 부여되는 고유 ID로, 메시지 단위 식별에 사용됨. |
| chat_room_id | INT unsigned | FK | X | 해당 메시지가 속한 채팅방을 식별하기 위한 외래키. `chat_rooms` 테이블의 `id`를 참조. |
| content | VARCHAR(255) |  |  | 사용자가 입력한 채팅 메시지 내용. 우선적으로 길이는 255로 제한하고, 차후 NoSQL시로 변경시 확장 예정 |
| is_read | BOOLEAN | Domain: TRUE, FALSE
Domain Value: FALSE | X | 해당 메시지가 수신자에 의해 읽혔는지를 표시하는 플래그. 읽음 처리 기능 구현에 활용됨. |
| created_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 메시지가 처음 작성된 시간으로, 채팅 정렬 기준으로 사용됨. |
| updated_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 메시지 수정 시각을 나타냄. 기본적으로 채팅은 수정되지 않지만 유연한 구조를 위해 포함. |
| deleted_at | TIMESTAMP |  | O | 메시지 삭제 요청 시각. Soft delete를 적용하여 데이터 복구와 감사 로그 목적에 대응 가능. |

### 관계도

> 메시지가 속한 채팅방 정보를 나타내기 위해, `chat_room_id`를 통해 chat_rooms 테이블로부터 id를 참조받습니다.
> 
> 
> 해당 메시지를 보낸 사용자를 나타내기 위해, `member_id`를 통해 members 테이블로부터 id를 참조받습니다.
> 

### 인덱싱 전략

1. **idx_chat_room_created_not_deleted**
    - **인덱스 컬럼:** `(chat_room_id, created_at DESC)`
    - **조건**: `deleted_at IS NULL`
    - **용도**: 채팅방 입장 시 삭제되지 않은 메시지를 최신순으로 조회할 때 사용.
    - **설명**
        
        채팅방 진입 시, 삭제되지 않은 메시지 중 최신 메시지를 빠르게 정렬하여 불러오기 위해 사용됨.
        
        `chat_room_id`로 필터링 후, `created_at DESC`로 정렬하여 성능 최적화.
        
        쿼리에서 `WHERE deleted_at IS NULL` 조건을 함께 사용하면 InnoDB의 **커버링 인덱스**로도 활용 가능함.
        

### Redis 전략

❌ **사용하지 않음**

메시지 자체의 조회 성능은 인덱스(`chat_room_id`, `created_at DESC`, `deleted_at IS NULL`)로 충분히 커버 가능하다고 판단.

Redis는 주로 "실시간 집계", "잦은 읽기/갱신"이 있는 데이터에 적합하며, 채팅 메시지는 순차적 INSERT 후 정렬 조회 위주이므로 Redis 캐싱 효율성이 낮음.

Redis에 메시지를 중복 저장하면 메시지 정합성, 삭제/복원 시 동기화 문제 등의 부작용이 발생할 수 있기에 최종적으로 적용하지 않기로 결정

# 알림 도메인

### nofications 테이블

회원에게 전송되는 알람에 정보를 기록하는 테이블입니다

| 이름 | 타입 | 제약 조건 | NULLABLE | 설명 |
| --- | --- | --- | --- | --- |
| id | INT unsigned | PRIMARY KEY, AUTO_INCREMENT | X | 각 알림에 부여되는 고유값으로, 알림 레코드를 식별하기 위해 사용됨. 자동 증가를 통해 충돌 없이 관리 가능 |
| chat_room_id | INT unsigned | FK | X | 알림이 생성된 채팅방을 추적하기 위해 사용. 채팅 기반 알림을 위해 `chat_rooms` 테이블의 `id`를 참조함 |
| content | VARCHAR(255) |  |  | 알림에 대한 내용을 텍스트로 저장. 마지막으로 전송된 채팅내용을 표시하기 위해 길이(255자)로 설정
채팅 길이가 너무 길어질 시 필터링 예정 |
| is_read | BOOLEAN | Domain: TRUE, FALSE
Domain Value: FALSE | X | 사용자가 알림을 확인했는지를 나타내는 플래그. 초기 상태는 `FALSE`이며, 알림 확인 시 `TRUE`로 변경됨 |
| created_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 알림이 생성된 시간을 저장. 정렬 기준 및 시간 기준 필터링 기능에 사용됨 |
| updated_at | TIMESTAMP | Default Value: CURRENT_TIME_STAMP | X | 알림이 수정된 시간을 저장. 일반적으로 읽음 처리 등 상태 변경 시점 기록을 위해 사용됨 |
| deleted_at | TIMESTAMP |  | O | 소프트 딜리트 처리를 위한 컬럼. 삭제된 알림을 물리적으로 제거하지 않고, 조회에서 제외 처리 가능 |

### 관계도

> 해당 알림을 받은 회원이 누구인지 나타내기 위해, `receiver_id`를 통해 **members** 테이블로부터 id를 참조받습니다.
> 

각 알림이 어떤 리소스에 대한 알림인지를 지정하기 위해 `target_type`, `target_id`를 조합하여 사용하나 실제 외래키 제약은 걸려있지 않습니다.
이 설계는 다양한 알림 종류(게시글, 팔로우 등)를 유연하게 처리하기 위함입니다.

### 인덱싱 전략

1. **idx_member_read_deleted**
    - **인덱스 컬럼:** `(member_id, is_read, deleted_at IS NULL)`
    - **용도:** 사용자의 알림 목록을 읽지 않은 기준으로 빠르게 조회할 때 사용
    - **설명:**
        
        사용자 마이페이지 또는 알림함 진입 시, 읽지 않은 알림만 필터링하여 최신순으로 빠르게 조회 가능.
        
        `deleted_at IS NULL` 조건으로 소프트 딜리트된 알림은 제외.
        
        `is_read` 조건을 포함함으로써 **읽지 않은 알림만 효율적으로 필터링** 가능.
        
2. **idx_member_created**
    - **인덱스 컬럼:** `(member_id, created_at DESC)`
    - **용도:** 사용자의 전체 알림을 최신순으로 정렬해 조회할 때 사용
    - **설명:**
        
        `알림 전체 보기` 기능 등에서 사용자에게 최근 알림을 빠르게 제공하기 위함.
        
        최신순 정렬을 위한 `created_at DESC` 포함.