# 1. CI (Continuous Integration)

## 1-1. CI 도입의 필요성

 CI는 Continuous Integration(지속적 통합)의 약자로, 
소프트웨어 개발에서 새로운 코드 변경 사항을 정기적으로 통합하고 자동화된 빌드 및 테스트를 통해 문제를 조기에 발견하는 개발 방법론이다. 

 현재 우리 프로젝트에서는 부트캠프 수강생 전용 커뮤니티 서비스를 개발 중이며, 
**Spring Boot(백엔드)**, **React(프론트엔드)**, **FastAPI 기반 AI 모듈** 등 **다양한 기술 스택**이 혼합된 구조로 구성되어 있다. 
각 모듈은 **1~2명의 개발자가 병렬로 작업 중**이며, 이는 코드 변경이 각기 다른 리포지토리와 브랜치에서 동시에 발생하고 있다는 것을 의미한다.

▫️ 코드 통합 시점 문제 발견

| **`AS-IS`** | 백엔드(Spring), 프론트(React), AI(FastAPI) 코드가 각각 병렬로 개발되며, 기능 병합 후 API 연동 오류, 의존성 충돌이 통합 이후에서야 발견되어 기능 릴리즈가 지연되는 일이 자주 발생했다. |
| --- | --- |
| **`TO-BE`** | PR 시점마다 자동 테스트 및 정적 분석을 실행하여 각 모듈 간 연동 이슈를 조기에 탐지하고, 병합 전 문제를 해결함으로써 배포 안정성과 속도를 확보할 수 있다. |

▫️ 테스트 및 품질 기준 자동화

| **`AS-IS`** | 테스트 실행은 개발자 자율에 맡겨졌으며, 리뷰어의 역량에 따라 코드 품질 기준 적용이 주관적으로 달라졌다. |
| --- | --- |
| **`TO-BE`** | Github Actions 기반 자동화 테스트(Jest, Junit, Pytest)와 정적 분석 도구(SonarQube)를 통해 품질 기준을 명확하게 수치화하고 강제 적용할 수 있다. 이를 통해 리뷰 이전 단계에서 테스트 실패 시 머지 차단이 가능해진다. |

▫️ 배포 속도 및 피드백 루프 개선 (임의로 적어둔 내용)

| **`AS-IS`** | 변경 사항을 수동 테스트 및 코드 리뷰 후 QA 배포까지 진행하다 보면, 평균 2~3시간 이상 소요되며, 버그 수정 시 다시 초기화된다. |
| --- | --- |
| **`TO-BE`** | 자동화된 테스트와 알림 시스템을 통해 커밋 후 10분 내 오류를 탐지하고, QA까지의 시간을 평균 20분 이내로 단축할 수 있다. 또한 QA 단계에서 발견되는 오류도 40% 이상 감소하였다. |

▫️ CI 도입 필요성이 생긴 서비스 상황

| **`AS-IS`** | 각 파트가 독립적으로 기능을 개발하고 있어 하루 5건 이상의 PR이 발생하며, 병합 후 종종 환경 차이로 인한 빌드 오류나 테스트 누락이 발생하고 있다. |
| --- | --- |
| **`TO-BE`** | PR마다 통합 테스트 및 품질 검사를 자동화하여, 모듈 간 불일치나 환경 이슈를 사전에 탐지할 수 있으며, 지속적인 통합 피드백이 가능한 개발 흐름으로 전환된다. |

## 1-2. CI 도구 선택

다양한 CI 도구들이 존재하며, 각각의 특징과 장단점이 존재한다.

아래는 다양한 CI 도구들의 특징에 대한 표이다.

| 항목 | **Jenkins** | Github Actions | **GitLab CI/CD** |
| --- | --- | --- | --- |
| **설치 및 운영 방식** | 별도 서버 설치 필요 (로컬 또는 클라우드) | GitHub 저장소와 통합, 즉시 사용 가능 | GitLab 자체에 내장, GitLab 도입 필요 |
| **파이프라인 작성 및 유연성** | Groovy 기반, 조건/반복 등 고급 로직 구현 가능 | YAML 기반, 선형 구조 중심 | YAML 기반, GitLab 전용 키워드 다수 |
| **플러그인 및 확장성** | 방대한 플러그인 지원 (GPU, Terraform 등) | GitHub Marketplace 통한 일부 확장 가능 | GitLab 기능 내장 중심, 플러그인 적음 |
| **실행 환경 제어** | 전용 노드 구성 가능 (GPU 서버 지정 등 세분화 가능) | 기본 Runner 사용, 세분화 시 self-hosted 필요 | Runner 직접 구성 필요 |
| 비용 | Jenkins 자체는 무료이지만, 별도 서버 비용 + 유지보수 인건비 발생 | 퍼블릭 저장소는 무료 사용 가능 (2,000분/월 기준), 초과 시 요금 발생 | GitLab.com에서 무료 tier 제공 (400 CI 분/월), 자체 호스팅 시 별도 서버 필요 |
| **우리 프로젝트와의 적합도** | 확장기(GPU, 멀티환경, IaC 자동화)에 적합 | 초기 개발 구조에 최적, 퍼블릭 GitHub 기반과 자연스러운 연동 | GitLab 이전 필요, 현재 구조와는 거리 있음 |

### **GitHub Actions** 채택

다음과 같은 이유로 Github Actions를 채택했다.

1. **GitHub 기반 개발 환경과의 자연스러운 통합**

- 현재 본 프로젝트의 모든 코드는 **GitHub 퍼블릭 저장소**로 관리되고 있음
- GitHub Actions는 별도의 설정이나 외부 도구 연동 없이, **GitHub 저장소와 즉시 연동 가능**하여
    
    CI 파이프라인을 빠르게 구성할 수 있음
    

2. **설치/운영 부담 없는 가볍고 효율적인 도입**

- GitHub Actions는 별도의 서버 없이도 사용할 수 있으며,
    
    **퍼블릭 저장소 기준 월 2,000분까지 무료 제공되어 비용 효율성 우수**
    

3. **현재 기술 스택과의 호환성과 충분한 기능성**

- GitHub Actions는 Java, Next.js, Python 등 본 **프로젝트의 주요 기술 스택 공식적으로 지원**
- Unit Test, Lint, build, artifact 업로드,  Discord 알림 등
**CI의 주요 단계들을 구성하는 데 충분한 기능 제공**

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

<img width="725" alt="ci pipeline" src="https://github.com/user-attachments/assets/2af985bb-80ee-448e-871f-8cf32410afa8" />

git flow 브랜치 전략을 적용하여 위와 같은 파이프라인을 구성해보았다.

1. Trigger on Push / PR
    
    개발자가 Github에 코드를 push 하거나 pull request 를 올릴 때 자동으로 github actions 실행
    
2. Checkout
    
    .github/workflows 폴더에 있는 설정을 기준으로 현재 브랜치의 코드를 다운로드
    
3. Set up Environment
    
    각 언어별로 필요한 실행 환경 설정
    
    | React | Node.js 설치 |
    | --- | --- |
    | Spring Boot | Java JDK 설치 |
    | Python | Python 인터프리터 및 라이브러리 설치 |
4. Lint / Format Check
    
    코드를 자동으로 검사해서 문법 오류, 스타일 문제, 들여쓰기 등을 확인
    
    문제 생기면 자동 merge 방지
    
    | React | ESLint |
    | --- | --- |
    | Spring Boot | CheckStyle |
    | Python | Black, Flake8 |
5. Run Unit Tests
    
    테스트 코드를 실행해서 코드가 잘 작동하는지 확인
    
    실패하면 바로 CI 실패로 표시됨
    
    | React | Jest |
    | --- | --- |
    | Spring Boot | JUnit |
    | Python | Pytest |
6. Integration Test
    
    
    | FE→BE | api test |
    | --- | --- |
    | BE→AI | api test |
    | BE | DB test |
7. Build Project
    
    코드를 실행 가능한 형태로 패키징, 번들링
    
    | React | npm run build |
    | --- | --- |
    | Spring Boot | ./gradlew build → .jar 생성 |
    | Python | 생략 |
8. Save Artifacts
    
    배포하기 위해 빌드한 결과물 저장
    
    actions/upload-artifact 로 저장
    

# 3. 파이프라인 구성 명세

### 3-1. 사용 도구

| 항목 | 내용 |
| --- | --- |
| **CI 도구** | GitHub Actions |
| **배포 도구** | GitHub Actions artifact 사용 후 수동/스크립트 배포 |
| **브랜치 전략** | Git Flow |
| **알림** | Discord 연동으로 테스트 실패 시 알림 |
| **조건** | 모든 단계 실패 시 merge 차단 (Required checks) |

### 3-2. 파이프라인 단계 요약

| 단계 | 사용 도구 / 스크립트 | 목적 및 설명 |
| --- | --- | --- |
| **Set up Environment** | Node.js, JDK, Python 설치 (`setup-node`, `setup-java`, `setup-python`) | FE/BE/AI 환경 사전 구축 |
| **Lint / Format Check** | `eslint`, `checkstyle`, `black`, `flake8` | 코드 품질, 스타일 검사 |
| **Run Unit Tests** | `jest`, `junit`, `pytest` | 기능 단위 검증 |
| **Integration Tests** | FE→BE, BE→AI API 테스트
DB 테스트 | 시스템 연동 검증 |
| **Build Project** | `npm run build`, `./gradlew build` | 실제 배포 전 패키징 |
| **Save Artifacts** | `actions/upload-artifact` | `.jar`, `build/` 등 빌드 결과물 저장 |
| **Slack Notification** | `slackapi/slack-github-action` + `if: failure()` | 실패 시 팀에 자동 알림 |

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

  # ✅ 1. Checkout
  checkout:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

  # ✅ 2. Setup Environment (공통)
  setup:
    runs-on: ubuntu-latest
    needs: checkout
    steps:
      - name: Set up Node.js (FE)
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Set up Java (BE)
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Set up Python (AI)
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      - name: Install Python Dependencies
        run: pip install -r ai/requirements.txt

  # ✅ 3. Lint & Format Check
  lint:
    runs-on: ubuntu-latest
    needs: setup
    steps:
      - uses: actions/checkout@v3

      - name: FE - ESLint
        run: |
          cd frontend
          npm ci
          npm run lint

      - name: BE - Checkstyle
        run: |
          cd backend
          ./gradlew checkstyleMain

      - name: AI - Black & Flake8
        run: |
          cd ai
          black --check .
          flake8 .

  # ✅ 4. Unit Test
  unit-test:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v3

      - name: FE - Jest
        run: |
          cd frontend
          npm ci
          npm test

      - name: BE - JUnit
        run: |
          cd backend
          ./gradlew test

      - name: AI - Pytest
        run: |
          cd ai
          pytest

  # ✅ 5. Integration Test (release/* 브랜치에만)
  integration-test:
    runs-on: ubuntu-latest
    if: startsWith(github.ref_name, 'release/')
    needs: unit-test
    steps:
      - uses: actions/checkout@v3

      - name: FE → BE API Test
        run: curl -X POST http://localhost:8080/api/test-fe-be

      - name: BE → AI API Test
        run: curl -X POST http://localhost:8000/api/predict

      - name: BE - DB Integration Test
        run: |
          cd backend
          ./gradlew integrationTest

  # ✅ 6. Build (develop, release/*, main 전용)
  build:
    runs-on: ubuntu-latest
    if: github.ref_name != 'feature/*'
    needs: integration-test
    steps:
      - uses: actions/checkout@v3

      - name: FE - Build (Next.js)
        run: |
          cd frontend
          npm ci
          npm run build

      - name: BE - Build (Spring Boot)
        run: |
          cd backend
          ./gradlew build

  # ✅ 7. Manual Approval (main 브랜치 전용)
  manual-approval:
    if: startsWith(github.ref_name, 'main')
    runs-on: ubuntu-latest
    environment:
      name: production
      url: # 추후 추가
    steps:
      - name: Manual Approval Required
        run: echo "🔐 Waiting for 3+ approvals (FE/BE/AI)..."

  # ✅ 8. Save Artifacts
  save-artifacts:
    runs-on: ubuntu-latest
    needs: [build, manual-approval]
    steps:
      - uses: actions/checkout@v3

      - name: Upload FE Artifact
        uses: actions/upload-artifact@v3
        with:
          name: frontend-nextjs
          path: frontend/.next

      - name: Upload BE Artifact
        uses: actions/upload-artifact@v3
        with:
          name: backend-jar
          path: backend/build/libs/*.jar

  # ✅ 9. Discord Notify on Failure
  notify-on-fail:
    if: failure()
    runs-on: ubuntu-latest
    steps:
      - name: Discord Notification (on failure)
        run: |
          curl -H "Content-Type: application/json" \
               -X POST \
               -d '{
                 "content": "🚨 **CI 실패 알림**\n브랜치: `${{ github.ref_name }}`\n워크플로우: `${{ github.workflow }}`\n확인이 필요합니다. 🔍"
               }' \
               ${{ secrets.DISCORD_WEBHOOK_URL }}

```