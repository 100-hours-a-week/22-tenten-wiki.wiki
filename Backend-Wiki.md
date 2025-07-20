<html>
<body>
<!--StartFragment--><html><head></head><body><h1>KTB 22조 Backend Wiki</h1>
<h3><a href="https://claude.ai/chat/%EC%97%AC%EA%B8%B0%EC%97%90_%EC%84%9C%EB%B9%84%EC%8A%A4_URL_%EC%82%BD%EC%9E%85">서비스 바로가기</a></h3>
<p><a href="https://claude.ai/chat/%EC%97%AC%EA%B8%B0%EC%97%90_%EB%B0%B1%EC%97%94%EB%93%9C_%EB%A0%88%ED%8F%AC_URL_%EC%82%BD%EC%9E%85">Backend Repository</a></p>
<h2>목차</h2>
<ul>
<li><a href="https://claude.ai/chat/a36523b2-25db-4b97-8e82-c68c2a314e4a#%EA%B0%9C%EB%B0%9C-%EC%9D%BC%EC%A0%95">개발 일정</a></li>
<li><a href="https://claude.ai/chat/a36523b2-25db-4b97-8e82-c68c2a314e4a#%EC%BB%A8%EB%B2%A4%EC%85%98-%EB%A3%B0">컨벤션 룰</a></li>
<li><a href="https://claude.ai/chat/a36523b2-25db-4b97-8e82-c68c2a314e4a#%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85">트러블 슈팅</a></li>
<li><a href="https://claude.ai/chat/a36523b2-25db-4b97-8e82-c68c2a314e4a#ERD">ERD</a></li>
<li><a href="https://claude.ai/chat/a36523b2-25db-4b97-8e82-c68c2a314e4a#API">API</a></li>
<li><a href="https://claude.ai/chat/a36523b2-25db-4b97-8e82-c68c2a314e4a#%EB%B0%B0%ED%8F%AC-%ED%99%98%EA%B2%BD-%EB%B0%8F-CI/CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8">배포 환경 및 CI/CD 파이프라인</a></li>
<li><a href="https://claude.ai/chat/a36523b2-25db-4b97-8e82-c68c2a314e4a#%EC%BD%94%EB%93%9C-%ED%92%88%EC%A7%88-%EA%B4%80%EB%A6%AC-%EB%8F%84%EA%B5%AC">코드 품질 관리 도구</a></li>
</ul>
<h2>개발 일정</h2>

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

</body></html><!--EndFragment-->
</body>
</html># KTB 22조 Backend Wiki
### [[서비스 바로가기](https://claude.ai/chat/%EC%97%AC%EA%B8%B0%EC%97%90_%EC%84%9C%EB%B9%84%EC%8A%A4_URL_%EC%82%BD%EC%9E%85)](여기에_서비스_URL_삽입)
[[Backend Repository](https://claude.ai/chat/%EC%97%AC%EA%B8%B0%EC%97%90_%EB%B0%B1%EC%97%94%EB%93%9C_%EB%A0%88%ED%8F%AC_URL_%EC%82%BD%EC%9E%85)](여기에_백엔드_레포_URL_삽입)

## 목차
- [[개발 일정](https://claude.ai/chat/a36523b2-25db-4b97-8e82-c68c2a314e4a#%EA%B0%9C%EB%B0%9C-%EC%9D%BC%EC%A0%95)](#개발-일정)
- [[컨벤션 룰](https://claude.ai/chat/a36523b2-25db-4b97-8e82-c68c2a314e4a#%EC%BB%A8%EB%B2%A4%EC%85%98-%EB%A3%B0)](#컨벤션-룰)
- [[트러블 슈팅](https://claude.ai/chat/a36523b2-25db-4b97-8e82-c68c2a314e4a#%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85)](#트러블-슈팅)
- [[ERD](https://claude.ai/chat/a36523b2-25db-4b97-8e82-c68c2a314e4a#ERD)](#ERD)
- [[API](https://claude.ai/chat/a36523b2-25db-4b97-8e82-c68c2a314e4a#API)](#API)
- [[배포 환경 및 CI/CD 파이프라인](https://claude.ai/chat/a36523b2-25db-4b97-8e82-c68c2a314e4a#%EB%B0%B0%ED%8F%AC-%ED%99%98%EA%B2%BD-%EB%B0%8F-CI/CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)](#배포-환경-및-CI/CD-파이프라인)
- [[코드 품질 관리 도구](https://claude.ai/chat/a36523b2-25db-4b97-8e82-c68c2a314e4a#%EC%BD%94%EB%93%9C-%ED%92%88%EC%A7%88-%EA%B4%80%EB%A6%AC-%EB%8F%84%EA%B5%AC)](#코드-품질-관리-도구)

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
**EditorConfig 설정**

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 모든 파일은 UTF-8 인코딩을 사용합니다.
end_of_line | lf | Unix 스타일의 줄바꿈(LF)을 사용합니다.
indent_style | space | 들여쓰기는 space 4칸을 기본으로 합니다.
insert_final_newline | true | 파일 마지막에 빈 줄을 삽입합니다.
trim_trailing_whitespace | true | 라인 끝의 불필요한 공백은 제거합니다.
max_line_length | 120 | 한 줄의 최대 길이는 120자로 제한합니다.

### 2. CheckStyle 설정
**Java 코딩 스타일 규칙**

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
**Git 커밋 메시지 규칙**

**커밋 메시지는 [BE - 유형] 커밋제목 형식을 따르며, 아래의 규칙을 따릅니다.**  

**제목 규칙**
- 제목은 "[BE - 유형] 커밋제목" 형식을 따릅니다.
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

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

#### 커밋 메시지 형식
```
[BE - 유형] 커밋제목

상세 설명 (선택 사항)
```

예시
```
[BE - FEAT] 사용자 로그인 기능 구현

JWT 토큰 기반 인증 시스템 추가
```

### 4. 브랜치 전략
**Git-flow 전략 사용**

**브랜치 명명 규칙**
- 모든 브랜치는 소문자를 사용하며, kebab-case 형태로 작성합니다.
- feature 브랜치: `유형/#이슈번호-브랜치명` (예: `fix/#123-user-info`)

**브랜치 종류**

Branch | 설명
-- | --
main | 배포 서버와 연결된 브랜치, 클라우드 prod 서버와 연결. 직접 작업 금지
hotfix | 배포 후 급한 버그 수정 시 사용. main에서 분기 후 develop에 merge
release | 버전별 개발 완료 기능 모음. 클라우드 dev 서버와 연결되어 QA 진행
develop | 기능별 개발 완료 브랜치. 개발 서버 연결로 직접 작업 금지
feature | 기능 개발 브랜치. develop에서 분기하여 진행

### 5. 이슈 및 PR 규칙
**이슈 생성 및 Pull Request 규칙**

**이슈 생성 규칙**
- 스프린트 일정, 기능 추가, 트러블 슈팅 세 가지 목적으로만 사용
- 제목: `[BE - 유형] 이슈 제목`
- 적절한 라벨 선택 및 tenten-22 project 할당

**PR 규칙**
- 제목: `[BE - 유형] PR 제목`
- 관련 이슈 close 필수
- feature 브랜치는 merge 후 삭제
- 적절한 라벨 선택

### 6. 추가 규칙
- PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.
- 한 번의 PR은 하나의 목적을 가져야 합니다.
- 코드 리뷰를 거친 후 병합을 수행합니다.
- 모든 개발자는 이 컨벤션을 준수해야 합니다.
- 규칙 변경이 필요한 경우 팀 전체의 합의를 거쳐야 합니다.

이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!

## 트러블 슈팅
- [[1. 트러블 슈팅 제목](https://claude.ai/chat/%EB%A7%81%ED%81%AC)](링크)

## ERD
[ERD URL] https://www.erdcloud.com/d/FN49p8pDBmZTZjC9b

## API
1. [API 인증 흐름](API 인증 흐름 링크)
2. [API 응답 규격](응답 규격 링크)
3. [에러 메세지 목록](에러 목록 링크)

## 배포 환경 및 CI/CD 파이프라인
관련 구성 및 파이프라인 설명 작성

## 코드 품질 관리 도구
**코드 품질 향상을 위한 도구들**

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig | 에디터 설정 통일 | 팀 전체 코딩 스타일 일관성 유지 |
| Checkstyle | Java 코딩 스타일 검사 | 정의된 코딩 컨벤션 준수 검증 |
| JaCoCo | 테스트 커버리지 측정 | 코드 테스트 품질 관리 |
| Java Test Fixtures | 테스트 데이터 관리 | 효율적인 테스트 환경 구성 |
| SonarQube | 정적 코드 분석 | 코드 품질 및 보안 취약점 검사 |