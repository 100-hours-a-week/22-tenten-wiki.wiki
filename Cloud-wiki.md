<h1>1단계: Big Bang 방식 수작업 배포 설계</h1>

***

<h1>2단계: CI(지속적 통합) 파이프라인 구축 설계</h1>

# 1. CI (Continuous Integration)

## 1-1. CI 도입의 필요성

 CI는 Continuous Integration(지속적 통합)의 약자로, 소프트웨어 개발에서 새로운 코드 변경 사항을 정기적으로 통합하고 자동화된 빌드 및 테스트를 통해 문제를 조기에 발견하는 개발 방법론이다. 

 현재 우리 프로젝트에서는 부트캠프 수강생 전용 커뮤니티 서비스를 개발 중이며, **Spring Boot(백엔드)**, **React(프론트엔드)**, **FastAPI 기반 AI 모듈** 등 **다양한 기술 스택**이 혼합된 구조로 구성되어 있다. 각 모듈은 **1~2명의 개발자가 병렬로 작업 중**이며, 이는 코드 변경이 각기 다른 리포지토리와 브랜치에서 동시에 발생하고 있다는 것을 의미한다.

<p>▫️ 코드 통합 시점 문제 발견</p>

AS-IS | 백엔드(Spring), 프론트(React), AI(FastAPI) 코드가 각각 병렬로 개발되며, 기능 병합 후 API 연동 오류, 의존성 충돌이 통합 이후에서야 발견되어 기능 릴리즈가 지연되는 일이 자주 발생했다.
-- | --
TO-BE | PR 시점마다 자동 테스트 및 정적 분석을 실행하여 각 모듈 간 연동 이슈를 조기에 탐지하고, 병합 전 문제를 해결함으로써 배포 안정성과 속도를 확보할 수 있다.


<!-- notionvc: 73088755-c984-47e9-8e8d-d350e7ee22d2 -->

<p>▫️ 테스트 및 품질 기준 자동화</p>

AS-IS | 테스트 실행은 개발자 자율에 맡겨졌으며, 리뷰어의 역량에 따라 코드 품질 기준 적용이 주관적으로 달라졌다.
-- | --
TO-BE | Github Actions 기반 자동화 테스트(Jest, Junit, Pytest)와 정적 분석 도구(SonarQube)를 통해 품질 기준을 명확하게 수치화하고 강제 적용할 수 있다. 이를 통해 리뷰 이전 단계에서 테스트 실패 시 머지 차단이 가능해진다.


<!-- notionvc: a8f6b466-8fb8-4b7f-98cf-89bcd26b3915 -->

<p>▫️ 배포 속도 및 피드백 루프 개선 (임의로 적어둔 내용)</p>

AS-IS | 변경 사항을 수동 테스트 및 코드 리뷰 후 QA 배포까지 진행하다 보면, 평균 2~3시간 이상 소요되며, 버그 수정 시 다시 초기화된다.
-- | --
TO-BE | 자동화된 테스트와 알림 시스템을 통해 커밋 후 10분 내 오류를 탐지하고, QA까지의 시간을 평균 20분 이내로 단축할 수 있다. 또한 QA 단계에서 발견되는 오류도 40% 이상 감소하였다.


<!-- notionvc: dc3caa99-2400-40dd-b308-86c90f2535d7 -->

<p>▫️ CI 도입 필요성이 생긴 서비스 상황</p>

AS-IS | 각 파트가 독립적으로 기능을 개발하고 있어 하루 5건 이상의 PR이 발생하며, 병합 후 종종 환경 차이로 인한 빌드 오류나 테스트 누락이 발생하고 있다.
-- | --
TO-BE | PR마다 통합 테스트 및 품질 검사를 자동화하여, 모듈 간 불일치나 환경 이슈를 사전에 탐지할 수 있으며, 지속적인 통합 피드백이 가능한 개발 흐름으로 전환된다.


<!-- notionvc: 2871cf38-ba0f-42ea-a5ab-9b70e565b54a -->

<h2>1-2. CI 도구 선택</h2>
<p>다양한 CI 도구들이 존재하며, 각각의 특징과 장단점이 존재한다.</p>
<p>아래는 다양한 CI 도구들의 특징에 대한 표이다.</p>

항목 | Jenkins | GitHub Actions | GitLab CI/CD | CircleCI | Travis CI
-- | -- | -- | -- | -- | --
설치 방식 | 직접 설치 |   |   |   |  
(on-premise) | GitHub에서 |   |   |   |  
바로 사용 | GitLab 포함 (self-hosted 가능) | 클라우드 기반 (self-hosted도 지원) | 클라우드 기반 |   |  
유연성 | 최고 수준 |   |   |   |  
(플러그인 기반으로 모든 걸 커스터마이징 가능) | GitHub 내에서 제한된 유연성 | GitLab 기능 tightly-coupled | 간편한 설정, 고급 기능도 가능 | 단순한 설정 |  
플러그인 생태계 | 방대 |   |   |   |  
(1500개 이상) | GitHub Marketplace | 자체 템플릿 + API | Orb 사용 (CircleCI만의 패키지) | 제한적 |  
UI/UX | 전통적인 UI, |   |   |   |  
사용자 정의 가능 | GitHub UI 내 통합 | GitLab UI 내 통합 | 깔끔한 대시보드 제공 | 비교적 단순 |  
파이프라인 작성 | Groovy (Declarative or Scripted Pipeline) | YAML 기반 워크플로우 | YAML 기반 .gitlab-ci.yml | YAML 기반 config.yml | YAML 기반 .travis.yml
실행 환경 | 에이전트 직접 구성 (로컬, VM, Docker 등) | GitHub에서 관리 (또는 self-hosted runner) | 공유/전용 Runner 사용 | 빠른 클라우드 머신 제공 | 공유 Runner
커뮤니티 & 문서 | 방대 + 오래됨 | 매우 활성화됨 | GitLab 사용자 기반에 집중 | DevOps 친화적 문서 | 점점 축소 중
주요 특징 | 자유도 매우 높음,  복잡한 작업에 적합 | GitHub에 최적화  워크플로우 관리 쉬움 | GitLab과 깊은 통합  DevOps full-stack | 빠르고 신뢰성 있음 | 단순한 프로젝트에 적합


<!-- notionvc: bcebddbd-324e-4153-9116-e79fdd08ea6b -->

### 초기: **GitHub Actions** 채택

본 프로젝트에서는 다음과 같은 이유로 **GitHub Actions**를 초기 CI 도구로 채택하였다.

- **빠른 자동화 도입 가능**
    
    Frontend, Backend, AI 모두 GitHub 저장소에 연동되어 있어 별도 서버 설치나 환경 구성 없이 **즉시 CI/CD 파이프라인 구성이 가능**하다.
    
- **비용 효율성**
    
    GitHub Free 요금제 내에서 제공되는 워크플로우 기능으로, **추가 비용 없이 효율적인 자동화 환경을 구축**할 수 있다.
    

→ **초기 단계에서는 ‘빠른 개발-배포 속도’가 핵심**이기 때문에, GitHub Actions를 통해 **가볍고 민첩한 CI/CD 도입이 가능**하다.

### 확장기: **Jenkins** 도입 예정

서비스의 규모가 커지고, 아키텍처가 복잡해지는 확장 단계에서는 다음과 같은 이유로 **Jenkins**를 CI 도구로 도입할 계획이다.

- **복잡한 워크플로우에 대한 유연한 대응력**
    
    조건문(`if`, `when`, `branch`), 반복문(`forEach`), 예외 처리(`try-catch`) 등 **Groovy 기반 스크립트로 정교한 파이프라인 구성**이 가능하다.
    
- **전용 Build Agent 구성 가능**
    
    예를 들어, **AI 모델 학습을 위한 GPU 서버(`gpu-node`)**, 프론트엔드/백엔드 전용 노드 등 **각 서비스 특성에 맞는 환경을 독립적으로 구성**할 수 있다.
    
- **IaC(Infra as Code)와의 긴밀한 통합**
    
    Jenkins는 Terraform, Ansible, Helm, Kubernetes 등과 직접 스크립트 또는 플러그인을 통해 연계가 가능하여, **CI/CD와 인프라 관리를 통합한 DevOps 환경** 구축이 가능하다.
    

→ 서비스가 성장함에 따라 Jenkins를 통해 **더 복잡한 빌드 로직, 환경별 배포 전략, 인프라 자동화까지 아우르는 통합 파이프라인**을 구축할 수 있다.

# 2. CI 파이프라인 다이어그램

### 2-1. 브랜치 전략

```
[ git flow 전략 ]

🟢 main        → 릴리즈 브랜치
🔵 develop     → 개발 메인 브랜치
🌱 feature/*   → 기능 개발 브랜치
🛠 hotfix/*   → 긴급 수정 브랜치
🔁 release/*   → 배포 준비 브랜치
```

### 2-2. CI 파이프라인 다이어그램

![ci pipeline.drawio (3).png](attachment:2cba9aa3-b250-4297-bb2d-bc4a8c5182fb:ci_pipeline.drawio_(3).png)

git flow 브랜치 전략을 적용하여 위와 같은 파이프라인을 구성해보았다.

아래는 상세 설명이다.

1. Trigger on Push / PR
    
    개발자가 Github에 코드를 push 하거나 pull request 를 올릴 때 자동으로 github actions 실행
    
2. Checkout
    
    .github/workflows 폴더에 있는 설정을 기준으로 현재 브랜치의 코드를 다운로드
    
3. Set up Environment
    
    각 언어별로 필요한 실행 환경 설정

React | Node.js 설치
-- | --
Spring Boot | Java JDK 설치
Python | Python 인터프리터 및 라이브러리 설치



4. Lint / Format Check
    
    코드를 자동으로 검사해서 문법 오류, 스타일 문제, 들여쓰기 등을 확인
    
    문제 생기면 자동 merge 방지

React | ESLint
-- | --
Spring Boot | CheckStyle
Python | Black, Flake8



5. Run Unit Tests
    
    테스트 코드를 실행해서 코드가 잘 작동하는지 확인
    
    실패하면 바로 CI 실패로 표시됨

React | Jest
-- | --
Spring Boot | JUnit
Python | Pytest



6. Integration Test


FE→BE | api test
-- | --
BE→AI | api test
BE | DB test



7. Build Project
    
    코드를 실행 가능한 형태로 패키징, 번들링


React | npm run build
-- | --
Spring Boot | ./gradlew build → .jar 생성
Python | 생략



8. Save Artifacts
    
    배포하기 위해 빌드한 결과물 저장
    
    actions/upload-artifact 로 저장

# 3. 파이프라인 구성 명세

### 3-1. 사용 도구

항목 | 내용
-- | --
CI 도구 | GitHub Actions
배포 도구 | GitHub Actions artifact 사용 후 수동/스크립트 배포
브랜치 전략 | Git Flow
알림 | Slack Webhook 연동으로 테스트 실패 시 알림
조건 | 모든 단계 실패 시 merge 차단 (Required checks)

### 3-2. 파이프라인 단계 요약

단계 | 사용 도구 / 스크립트 | 목적 및 설명
-- | -- | --
Set up Environment | Node.js, JDK, Python 설치 (setup-node, setup-java, setup-python) | FE/BE/AI 환경 사전 구축
Lint / Format Check | eslint, checkstyle, black, flake8 | 코드 품질, 스타일 검사
Run Unit Tests | jest, junit, pytest | 기능 단위 검증
Integration Tests | FE→BE, BE→AI API 테스트DB 테스트 | 시스템 연동 검증
Build Project | npm run build, ./gradlew build | 실제 배포 전 패키징
Save Artifacts | actions/upload-artifact | .jar, build/ 등 빌드 결과물 저장
Slack Notification | slackapi/slack-github-action + if: failure() | 실패 시 팀에 자동 알림

### 3-3. 설정 및 스크립트 명세 (테스트 필요)

```yaml
name: CI Pipeline

on:
  pull_request:
    branches:
      - develop
      - 'release/**'
      - main

jobs:
  setup:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      # Node.js (React)
      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      # Java JDK (Spring Boot)
      - name: Set up Java
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'

      # Python (AI)
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      - name: Install Python Dependencies
        run: pip install -r ai/requirements.txt

  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: FE - ESLint
        run: |
          cd frontend
          npm install
          npm run lint

      - name: BE - CheckStyle
        run: |
          cd backend
          ./gradlew checkstyleMain

      - name: AI - Black + Flake8
        run: |
          cd ai
          black --check .
          flake8 .

  unit-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: FE - Jest
        run: |
          cd frontend
          npm install
          npm test

      - name: BE - JUnit
        run: |
          cd backend
          ./gradlew test

      - name: AI - Pytest
        run: |
          cd ai
          pytest

  integration-test:
    runs-on: ubuntu-latest
    if: github.ref != 'refs/heads/feature/*'
    steps:
      - uses: actions/checkout@v3

      - name: FE → BE API Test
        run: curl -X POST http://localhost:8080/api/test-fe-be

      - name: BE → AI API Test
        run: curl -X POST http://localhost:8000/api/predict

      - name: BE DB Test
        run: |
          cd backend
          ./gradlew integrationTest  # 통합 테스트 시나리오 기반으로 실행

  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: FE - Build React
        run: |
          cd frontend
          npm install
          npm run build

      - name: BE - Build Spring Boot
        run: |
          cd backend
          ./gradlew build

  artifact:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v3

      - name: Upload React Build
        uses: actions/upload-artifact@v3
        with:
          name: frontend-build
          path: frontend/build

      - name: Upload Backend JAR
        uses: actions/upload-artifact@v3
        with:
          name: backend-jar
          path: backend/build/libs/*.jar

  notify:
    runs-on: ubuntu-latest
    if: failure()
    steps:
      - name: Slack Notification
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": "❌ CI 실패 - 워크플로: ${{ github.workflow }} | 브랜치: ${{ github.ref_name }}"
            }

```

***

<h1>3단계: CD(지속적 배포) 파이프라인 구축 설계</h1>
