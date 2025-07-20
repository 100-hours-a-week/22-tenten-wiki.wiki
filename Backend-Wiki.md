# KTB 22조 Backend Wiki
### [서비스 바로가기](www.kakaobase.com)
[Backend Repository](https://github.com/100-hours-a-week/22-tenten-be)
<br />
## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

## 개발 일정

기간 | 주요 작업
-- | --
04/01 ~ 04/11 | 서비스 기획
04/14 ~ 04/27 | 설계
04/28 ~ 05/11 | MVP 1차 개발
05/12 ~ 05/25 | 홍보 및 유지 보수
05/26 ~ 06/08 | MVP 2차 개발
06/09 ~ 06/28 | 유지보수 및 리팩토링
06/09 ~ 06/28 | MVP 3차 개발
06/09 ~ 06/28 | 유지 보수 및 문서화

## 목차
- [개발 일정](#개발-일정)
- [컨벤션 룰](#컨벤션-룰)
- [트러블 슈팅](#트러블-슈팅)
- [ERD](#ERD)
- [API](#API)
- [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
- [코드 품질 관리 도구](#코드-품질-관리-도구)

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| 04/01 ~ 04/11 | 서비스 기획 |
| 04/14 ~ 04/27 | 설계 |
| 04/28 ~ 05/11 | MVP 1차 개발 |
| 05/12 ~ 05/25 | 홍보 및 유지 보수 |
| 05/26 ~ 06/08 | MVP 2차 개발 |
| 06/09 ~ 06/28 | 유지보수 및 리팩토링 |
| 06/09 ~ 06/28 | MVP 3차 개발 |
| 06/09 ~ 06/28 | 유지 보수 및 문서화 |

## 컨벤션 룰
### 1. 코드 스타일 가이드

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 모든 파일은 UTF-8 인코딩을 사용합니다.
end_of_line | lf | Unix 스타일의 줄바꿈(LF)을 사용합니다.
indent_style | space | 들여쓰기는 space 4칸을 기본으로 합니다.
insert_final_newline | true | 파일 마지막에 빈 줄을 삽입합니다.
trim_trailing_whitespace | true | 라인 끝의 불필요한 공백은 제거합니다.
max_line_length | 120 | 한 줄의 최대 길이는 120자로 제한합니다.

### 2. CheckStyle 설정

항목 | 규칙
-- | --
클래스명 | PascalCase (예: UserService)
변수명 및 메서드명 | camelCase (예: getUserInfo)
상수명 | UPPER_SNAKE_CASE (예: MAX_COUNT)
패키지명 | 모두 소문자, 점(.)으로 구분 (예: com.main.domain)
탭 사용 | 4개의 공백
줄 바꿈 | 중괄호 {}는 항상 새 줄에 작성
최대 라인 길이 | 1000자
제어문 블록 {} | 항상 사용 (if, for, while 등)
연산자 배치 | 단일 연산인 경우 한줄로 표기, 복합연산인 경우 두 줄로 나눔
import 순서 | 자동 정렬 설정
주석 스타일 | //는 한 줄 주석, /* */는 여러 줄 주석 사용

### 3. 커밋 메시지 컨벤션

**제목 규칙**
- 제목은 "[BE - 유형] 커밋제목" 형식을 따릅니다.
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

  > 예시: [FEAT] JWT 토큰 기반 인증 시스템 구현

**커밋 유형 종류**
다음 커밋 유형은 issue, PR제목에도 사용됩니다.

타입 | 설명
-- | --
FEAT | 새로운 기능 추가
FIX | 버그 수정
DOCS | 문서 수정
STYLE | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우
REFACTOR | 코드 리팩토링
TEST | 테스트 코드, 리팩토링 테스트 코드 추가
CHORE | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
DESIGN | CSS 등 사용자 UI 디자인 변경
COMMENT | 필요한 주석 추가 및 변경
RENAME | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
REMOVE | 파일을 삭제하는 작업만 수행한 경우
!BREAKING CHANGE | 커다란 API 변경의 경우
!HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우

### 4. 브랜치 전략
**Git-flow 전략 사용**

**브랜치 명명 규칙**
- 모든 브랜치는 소문자를 사용하며, kebab-case 형태로 작성합니다.
- feature 브랜치명은 `커밋유형/#이슈번호-브랜치명`양식으로 작성합니다.
- 작성시에는 해당 브랜치가 파생된 이슈번호를 포함해야합니다.

  > 예시: `fix/#123-user-info`

**브랜치 종류**

Branch | 설명
-- | --
main | 배포 서버와 연결된 브랜치, 클라우드 prod 서버와 연결. 직접 작업 금지
hotfix | 배포 후 급한 버그 수정 시 사용. main에서 분기 후 develop에 merge
release | 버전별 개발 완료 기능 모음. 클라우드 dev 서버와 연결되어 QA 진행
develop | 기능별 개발 완료 브랜치. 개발 서버 연결로 직접 작업 금지
feature | 기능 개발 브랜치. develop에서 분기하여 진행

### 5. issue 생성 규칙
- 스프린트 일정, 기능 추가, 트러블 슈팅 세 가지 목적으로만 사용해야 합니다.
- issue 생성 후에는 적절한 라벨을 선택해야 합니다
- issue 생성 후 Milistone은 현재 Sprint 기간에 맞는 것을 할당합니다.

#### 1) Sprint issue
- 스프린트 기간내 일정관리 및 기능 추가 issue를 관리하기 위한 issue입니다.
- 제목은 `[Spirnt#N] issue제목`양식으로 작성합니다. N에는 현재 기간에 맞는 스프린트 단위를 기입합니다.

  > 예시: `[Sprint#2] 백엔드 설계`

- 후술 될 기능 추가 issue는 Sprint issue의 sub-issue로 생성합니다.
- 생성후 label은 "스프린트-일정"을 할당합니다.
- 칸반보드의 가독성을 위해 project에 포함하지 않습니다

**issue 양식**
```
| 이름 (업무 항목)                     | 기간                               | 담당자 |
|--------------------------------------|------------------------------------|--------|
| [업무 이름 - 단계]                   | 2025년 00월 00일 → 2025년 00월 00일 |  |
```

#### 2) 기능 추가 issue
- 제목은 `[BE - 커밋유형] 이슈 제목` 양식으로 작성합니다.

  > [BE - FEAT] 로그인 기능 구현

- Sprint issue에 sub-issue로 생성해야 합니다.
- issue 생성후 tenten-22 project를 선택해야 합니다.
- issue 생성후 Projects에 tenten-22 project를 할당해야 합니다.
- Projects의 start_at에 issue생성 시간을, end_at에 issue를 close한 날짜를 할당해야 합니다.

**issue 양식**
```
## :loudspeaker: 이슈 내용
> 간단한내용...
## :page_with_curl: 상세 내용
- 상세내용...
## :heavy_check_mark: 체크리스트
- [ ] 완료할 기능...
- [x] 완료한 기능...
## :round_pushpin: 참고 내용
```

#### Trouble shooting issue
- 트러블 슈팅 기록을 위한 이슈입니다.
- 제목은 `YYYY-MM-DD 트러블 슈팅 제목`양식으로 작성합니다.
- Sprint issue에 sub-issue로 생성해야 합니다.
- issue 생성후 Projects에 tenten-22 project를 할당해야 합니다.
- Projects의 start_at에 issue생성 시간을, end_at에 issue를 close한 날짜를 할당해야 합니다.

**issue 양식**
```
## 🐞 에러 내용


## 🔍 원인 분석
- 


## ✅ 해결 방법
- 

## 회고
-
```

### 6.**PR 생성 규칙**
- 제목은 `[BE - 커밋유형] PR 제목`양식으로 작성합니다.

  > 예시: [BE - FEAT] 로그인 기능 구현 완료

- PR은 양식에 맞추어 목표를 명확히 해야합니다.
- PR이 승인되었거나 close되었다면 관련 이슈는 close해야합니다.
- feature 브랜치는 PR이 승인되었으면 삭제해야합니다.
- PR 생성 후에는 적절한 label을 선택해야 합니다.
- PR은 프로젝트 할당을 하지 않습니다.

> PR 양식
```bash
## 📍 PR 타입 (하나 이상 선택)
- [ ] 기능 추가
- [ ] 버그 수정
- [ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트
- [ ] 기타 사소한 수정

## ❗️ 관련 이슈 링크
Close #

## 📌 개요
- 

## 🔁 변경 사항

## 👀 기타 더 이야기해볼 점

## ✅ 체크 리스트
- [ ] PR 템플릿에 맞추어 작성했어요.
- [ ] 변경 내용에 대한 테스트를 진행했어요.
- [ ] 프로그램이 정상적으로 동작해요.
- [ ] PR에 적절한 라벨을 선택했어요.
- [ ] 불필요한 코드는 삭제했어요.
```

## 트러블 슈팅
- [[1. 트러블 슈팅 제목](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크)

## ERD
<img width="5100" height="1822" alt="KTB-kakaobase" src="https://github.com/user-attachments/assets/cf9e6b82-9d96-43c1-b708-376481f45d9f" />

### [ERD URL](https://www.erdcloud.com/d/excDKgBcWhvuCH37H)
### [테이블 정의서](https://uncovered-foundation-afb.notion.site/22-1d6e8c1f3a3f804b919ae5aadfc448fd?pvs=74)

## API
- 
### [API 명세서](https://docs.google.com/spreadsheets/d/1xEi_r5-UFi1kUYU6i8QNAXA-4eQ4AHeM7vaeXRbFDgw/edit?gid=1878554884#gid=1878554884)
### [API 가이드 라인](https://uncovered-foundation-afb.notion.site/API-1d9e8c1f3a3f80288df1edf5ad253208?pvs=74)

## 배포 환경 및 CI/CD 파이프라인


## 코드 품질 관리 도구

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig | 에디터 설정 통일 | 팀 전체 코딩 스타일 일관성 유지 |
| Checkstyle | Java 코딩 스타일 검사 | 정의된 코딩 컨벤션 준수 검증 |
| JaCoCo | 테스트 커버리지 측정 | 코드 테스트 품질 관리 |
| Java Test Fixtures | 테스트 데이터 관리 | 효율적인 테스트 환경 구성 |
| SonarQube | 정적 코드 분석 | 코드 품질 및 보안 취약점 검사 |