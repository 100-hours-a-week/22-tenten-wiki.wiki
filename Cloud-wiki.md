<h1>1단계: Big Bang 방식 수작업 배포 설계</h1>

***

<h1>2단계: CI(지속적 통합) 파이프라인 구축 설계</h1>

<h1>1. CI (Continuous Integration)</h1>
<h2>1-1. CI 도입의 필요성</h2>
<p>CI는 Continuous Integration(지속적 통합)의 약자로, 소프트웨어 개발에서 새로운 코드 변경 사항을 정기적으로 통합하고 자동화된 빌드 및 테스트를 통해 문제를 조기에 발견하는 개발 방법론이다.</p>
<p>현재 우리 프로젝트에서는 부트캠프 수강생 전용 커뮤니티 서비스를 개발 중이며, <strong>Spring Boot(백엔드)</strong>, <strong>React(프론트엔드)</strong>, <strong>FastAPI 기반 AI 모듈</strong> 등 <strong>다양한 기술 스택</strong>이 혼합된 구조로 구성되어 있다. 각 모듈은 <strong>1~2명의 개발자가 병렬로 작업 중</strong>이며, 이는 코드 변경이 각기 다른 리포지토리와 브랜치에서 동시에 발생하고 있다는 것을 의미한다.</p>
<p>▫️ 코드 통합 시점 문제 발견</p>

AS-IS | 백엔드(Spring), 프론트(React), AI(FastAPI) 코드가 각각 병렬로 개발되며, 기능 병합 후 API 연동 오류, 의존성 충돌이 통합 이후에서야 발견되어 기능 릴리즈가 지연되는 일이 자주 발생했다.
-- | --
TO-BE | PR 시점마다 자동 테스트 및 정적 분석을 실행하여 각 모듈 간 연동 이슈를 조기에 탐지하고, 병합 전 문제를 해결함으로써 배포 안정성과 속도를 확보할 수 있다.


<h3>3-3. 설정 및 스크립트 명세 (테스트 필요)</h3>
<pre><code class="language-yaml">name: CI Pipeline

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
        run: curl -X POST &lt;http://localhost:8080/api/test-fe-be&gt;

      - name: BE → AI API Test
        run: curl -X POST &lt;http://localhost:8000/api/predict&gt;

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
              &quot;text&quot;: &quot;❌ CI 실패 - 워크플로: ${{ github.workflow }} | 브랜치: ${{ github.ref_name }}&quot;
            }

</code></pre>
<!-- notionvc: c3916399-f9c5-4f70-8b60-866554a3331d -->


***

<h1>3단계: CD(지속적 배포) 파이프라인 구축 설계</h1>
