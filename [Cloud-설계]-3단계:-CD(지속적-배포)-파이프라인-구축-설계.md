# 1. CD

### 1-1. CD 도입의 필요성

본 프로젝트는 부트캠프 수강생 전용 커뮤니티 플랫폼이다. 프론트엔드는 Next.js, 백엔드는 Spring Boot, AI 기능은 FastAPI 기반으로 구성되어 있다. 프론트와 백엔드, AI는 각기 다른 개발자가 병렬로 작업하며, 기능 단위 PR 및 머지가 매일 발생한다.

기존에는 GitHub Actions로 CI 파이프라인은 자동화되었으나, 배포는 수동으로 이루어져 여러 문제가 발생하였다:

- 수동 복사 및 명령어 실행 중 누락 또는 오류 발생
- QA 테스트 이후에도 반영이 지연되어 피드백 루프가 길어짐
- 배포 이력 추적 어려움으로 운영 혼선 유발
- 운영 서버에 직접 접속이 필요하여 보안 리스크 존재

### 1-2. CD 도입의 기대 효과

- 기능 반영 속도 개선

| **`AS-IS`** | 평균 n시간 소요되는 수동 배포, 기능 반영 지연 |
| --- | --- |
|  | 커뮤니티 기능, 알림, UI 등 매일 PR 병합됨 → **자동 반영으로 피드백 루프 단축 필요** |
| **`TO-BE`** | 평균 10분 이내 자동 반영 (release 머지 시 CD 트리거) |
- 배포 오류 방지 및 자동 롤백

| **`AS-IS`** | 수동 복사·접속으로 인한 배포 오류, 누락 발생 |
| --- | --- |
|  | 소규모 팀이 각 모듈을 병렬로 개발 → **운영 효율과 정확성 확보 필요** |
| **`TO-BE`** | Health Check 실패 시 자동 롤백 |
- AI 기능 반복 실험 자동화

| **`AS-IS`** | AI 기능 개선 주기 짧음, 반복 배포 필요 |
| --- | --- |
|  | 유튜브 요약·소셜봇 등 AI는 **배포-실험 루프가 매우 잦음** |
| **`TO-BE`** | AI 서버에 대한 빠른 배포 및 자동 롤백으로 실험 속도 향상 |
- QA 피드백 반영 속도 향상

| **`AS-IS`** | QA 피드백 반영까지 최대 2일 소요 |
| --- | --- |
|  | QA 완료 후에도 수동 배포로 반영 지연 → 협업 비효율 |
| **`TO-BE`** | QA 후 바로 운영 반영 가능한 구조 (release → dev 자동 / main → prod 수동 승인) |

### 1-3. CD 도구 선택 - **GitHub Actions + AWS CodeDeploy + ALB**

이 조합은 다음과 같은 이유로 채택했다:

- **GitHub Actions**는 CI/CD 통합을 위한 클라우드 네이티브 워크플로우 시스템
- **CodeDeploy**는 AWS에서 관리하는 배포 자동화 도구로, 롤백과 Health Check 지원
- *ALB (Application Load Balancer)**는 Blue-Green 배포 전략 실현의 핵심 컴포넌트

1. **기존 CI와의 연계성 극대화**

- 프로젝트는 이미 **GitHub Actions 기반의 CI 파이프라인**을 사용하고 있다.
    
    (빌드, 유닛 테스트, 정적 분석, 린트 등 자동화 완료됨)
    
- **CI 결과물 (Artifact)** 을 CD 단계에서 그대로 사용할 수 있어 **작업 이중화가 없음**
- GitHub Actions는 단일 워크플로우 YAML 내에서 **CI → CD로 직렬 연계**가 가능
    - 예: `jobs.build` → `jobs.deploy` 순차 실행

2. **설치 및 운영 부담 없음**

| 도구 | 요구 사항 | GitHub Actions와 비교 |
| --- | --- | --- |
| Jenkins | EC2 + Plugin 설치 + Agent 구성 | ❌ 별도 서버 필요 |
| GitLab CI | GitLab Server + Runner 구성 | ❌ CI/CD 환경 구축 필요 |
| Spinnaker | Kubernetes + Daemon 서비스 | ❌ 복잡한 설정 |
| **GitHub Actions** | GitHub 계정만 있으면 사용 가능 | ✅ 클라우드 통합형 솔루션 |
- **GitHub Actions는 SaaS형 CI/CD**로, 서버 설치나 유지보수 불필요
- 기본적으로 **퍼블릭 저장소는 월 2,000분까지 무료**
- 워크플로우가 리포지토리에 포함되어 있어 **버전 관리와 리뷰가 쉬움**
- **배포 인프라(EC2, GCP 등)에 SSH만 열려 있으면 어디든 배포 가능**

3. **GitHub 기반 DevOps 문화와의 통합성**

- 전체 개발 플로우를 GitHub 안에서 통일할 수 있음

```
PR → 코드 리뷰 → Merge → CI 빌드 → CD 배포 → GitHub Release 태깅
```

- **GitHub Secrets**를 사용해 SSH 키, 서버 IP, API 토큰 등의 민감 정보를 안전하게 관리
    - `AWS_SSH_KEY`, `GCP_SA_KEY`, `SERVER_IP`, `DISCORD_WEBHOOK_URL` 등
- 워크플로우가 PR 단위로 작동하므로 **코드 변경 → 테스트 → 배포**까지 전부 traceable함
- Slack/Discord 연동, GitHub Release 자동화, Labels & Checks 연동 등 **GitHub Actions 생태계 플러그인과 궁합이 매우 좋음**

4. **CodeDeploy + ALB의 강력한 조합**

- **CodeDeploy**는 AWS 서비스이므로 EC2, ALB, ASG와 **자연스럽게 연동**
- `.appspec.yml` 기반으로 배포 스크립트 정의 가능
- **Blue-Green 배포 전략에 최적화됨**
    - 배포 중 green Target Group에 신규 버전 배포
    - Health Check 성공 시 ALB 트래픽 전환
    - 실패 시 기존 blue로 자동 롤백

# 2. CD 파이프라인 설계

### 2-1. CD 배포 전략 - Blue-Green

| 항목 | 내용 |
| --- | --- |
| 배포 방식 | Blue-Green |
| 구성 | ALB와 연결된 두 개의 Target Group (blue, green) |
| 배포 순서 | 현재 인스턴스는 1개만 유지, 배포 시 신규 인스턴스(green) 생성 후 헬스체크, 전환 성공 시 이전 인스턴스(blue) 제거 |
| 롤백 방식 | green 헬스체크 실패 시 blue 유지, green 제거 |
| AI 서버 | GCP VM 기반, Rolling 방식으로 별도 배포 |

 우리 서비스는 초기 개발 진행 중이므로 **빠른 기능 개발과 반복적인 배포**가 일상적이며, **개발자 간 협업과 실사용자 서비스 안정성**을 동시에 만족시켜야 한다. 

 아래와 같은 이유로 Blue-Green 배포전략을 주 전략으로 선택했다.

1. **자주 배포되는 구조**

- 팀 내에서 **Next.js 프론트, Spring Boot 백엔드, FastAPI AI 모듈**을 병렬로 개발 중이다.
- 코드 변경이 빈번하고, `release/*` 단위의 배포가 매일 발생하기 때문에,
안정적으로 배포하면서도 **기존 인프라에 영향을 주지 않아야 한다.**

2. **무중단 배포가 개발 효율을 높인다**

- **기존 인스턴스를 종료하지 않고 새로운 버전에 헬스체크 후 전환하는 구조**는
개발자 입장에서 디버깅이 간편하고, 배포 실험 실패 시에도 **즉시 복귀가 가능**하다.
- 이를 통해 **"기능 개발 → 테스트 배포 → 실험 → 개선" 루프를 단절 없이 이어갈 수 있다.**

3. **실제 사용자 서비스가 중단되면 안 된다**

- 사용자는 커뮤니티 서비스를 통해 학습, 소통, 알림 기능을 실시간으로 이용한다.
- 배포 중 잠깐이라도 서비스가 끊기면 **체감 불편이 매우 크다.**
- Blue-Green 구조를 통해 **무중단으로 트래픽을 새로운 버전으로 스위칭**하고,
문제가 생기면 **즉시 이전 버전으로 되돌릴 수 있는 구조는 사용자 경험을 보호하는 데 필수적이다.**

4. **실패 대비 + 안정성 확보**

- green 인스턴스에서 문제가 발생할 경우에도 기존 blue 인스턴스를 유지하므로
**위험 없는 테스트와 안정적인 운영이 가능**하다.
- 특히 AI 서버와의 통신이 중요한 구조에서 **Spring Boot BE가 불안정하게 배포되면 전체 서비스에 영향을 주기 때문에**, 스왑 전 확인이 가능한 구조가 중요하다.

1. AI 서버는 Rolling 배포 전략을 사용한 이유
- GCP에서 GPU 인스턴스는 비용이 높아 **Blue-Green처럼 두 개를 유지하기 비효율적**임
- FastAPI는 단일 인스턴스로 운영되며, 요청 분산 필요가 낮아 **Rolling 방식으로도 안정적인 배포 가능**

### 2-2. CD 파이프라인 다이어그램

📌 전체 아키텍처 구성도
![tenten-cloud-2, 3단계 drawio](https://github.com/user-attachments/assets/d4384c37-1b3b-4aa3-b53c-426b88619793)

📌 파이프라인 흐름도
<img width="609" alt="CD Pipeline" src="https://github.com/user-attachments/assets/0a283e17-9fe3-4aa4-b4c2-57bb346c3205" />


### 2-3.  롤백 전략

 배포가 완료되면, 신규 버전(green 인스턴스)이 연결된 Target Group에 대한 **Health Check**를 수행한다.

정상적으로 동작하는 경우에만 **ALB 트래픽을 기존 blue → 신규 green으로 전환**하며, 실패 시에는 기존 blue 인스턴스를 그대로 유지한다.

**✅ Health Check 기준**

각 프레임워크의 기본 Health API를 활용하여 설정함

구조는 다르지만, 모두 응답성 + 상태 확인 목적에 부합

- Next.js: 커스텀 라우트 `/api/health`
- Spring Boot: `/actuator/health` (기본 지원)
- FastAPI: 커스텀 구현 `/status` with JSON response

```bash
# 프론트엔드 (Next.js)
GET /api/health
응답 시간: 5초 이내
HTTP Status: 200

# 백엔드 (Spring Boot)
GET /actuator/health
응답 본문에 "status":"UP" 포함
응답 시간: 5초 이내

# AI (FastAPI)
GET /status
응답 JSON: {"status": "ready"}
최대 90초간 polling
```

**🔄 롤백 절차**

```bash
[1] 신규 인스턴스(green)에 배포 완료

[2] 배포 후, Health Check endpoint 호출
     └ 응답 실패 / 타임아웃 / 예상 응답값 불일치 시

[3] ALB TargetGroup 스왑 중단

[4] green 인스턴스 종료 및 Auto Scaling Group에서 제거

[5] 이전 blue 인스턴스는 그대로 유지 → 트래픽 복구

[6] 로그 업로드 + Discord 알림 전송
```

### 2-4. 모니터링 전략 (CloudWatch + Grafana + Discord)

✅ 전체 구조 개요

- 모든 서비스(FE, BE, AI)의 로그 및 상태 지표는 **CloudWatch Logs + Metrics**로 통합 수집한다.
- 수집된 데이터는 **Grafana 대시보드**에서 실시간으로 시각화되고, **알람 조건을 만족하면 Discord로 알림이 전송된다.**
- 배포 후 이상이 감지되면 자동으로 **롤백을 수행**하며, 로그는 S3에 업로드된다.

**📦 CloudWatch 설정**

| 항목 | 설명 |
| --- | --- |
| 수집 대상 | EC2 내 FE/BE 로그 (`/var/log`, `nohup.out`), AI 서버 로그 (GCP → Cloud Logging → forward 가능) |
| 로그 그룹 | `/cd/dev/frontend`, `/cd/prod/backend` 등 서비스/환경 기준으로 구분 |
| 메트릭 예시 | CPU, Memory, Network I/O, Request Count, 5xx Error Count |
| 필터 예시 | `ERROR`, `Exception`, `Traceback`, `500`, `timeout`, `ConnectionRefused` 등 |
| 알람 조건 | 메트릭 초과, 특정 에러 탐지, HTTP 응답 이상 감지 등 |

📊 Grafana 대시보드 연동

| 항목 | 설정 |
| --- | --- |
| Data Source | CloudWatch Plugin 사용 (IAM Role 연결 or Access Key) |
| 주요 패널 | 요청 수, 평균 응답 시간, CPU 사용률, 에러 로그 추이 |
| 환경 구분 | Dashboard 변수로 `env=dev/prod`, `service=fe/be/ai` 선택 가능 |
| 실시간 시각화 | 1분 단위 refresh / 실시간 알림 rule 가능 (alert rule ↔ webhook) |

📣 Discord 알림 연동

**알림 트리거 시나리오**

- ✅ 배포 성공 알림
- ❌ Health Check 실패
- 🚨 로그 기반 에러 탐지 (`Exception`, `500`, 등)
- 🔁 롤백 수행 결과

**전송 형식**:

```json
{
  "content": "🚨 [CD 알림] 백엔드 서비스 에러 발생\n🕓 시각: 2025-04-23 15:42\n📂 로그: s3://log-bucket/backend_logs/2025-04-23.log"
}
```

**설정 방법**

- Grafana의 `Alert → Notification Channels`에서 Discord Webhook URL 입력

🗂 S3 로그 업로드 및 Lifecycle 정책

| 항목 | 내용 |
| --- | --- |
| 저장 위치 | `s3://bucket/backend_logs` |
| 자동 삭제 | Lifecycle Rule로 7일 후 만료 설정 |
| 로그 업로드 스크립트 | CodeDeploy hook에 포함 |

# 3. CD 파이프라인 구성 명세

### 3-1. 환경 구성

| 항목 | 구성 |
| --- | --- |
| 서버 접근 | EC2: PEM Key / GCP: gcloud ssh |
| 시크릿 관리 | GitHub Secrets (SSH 키, IP 등) |
| 환경변수 | `.env`는 서버에 미리 배포 (artifact 포함 X) |

### 3-2. Github Actions CD yaml

```yaml
name: CD Pipeline

on:
  push:
    branches:
      - 'release/**'
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Upload to S3
        run: |
          zip -r dev.zip ./artifacts
          aws s3 cp dev.zip s3://my-cd-bucket/dev/dev.zip

      - name: Create Deployment
        run: |
          aws deploy create-deployment \
            --application-name my-app \
            --deployment-group-name dev-group \
            --s3-location bucket=my-cd-bucket,key=dev/dev.zip,bundleType=zip \
            --deployment-config-name CodeDeployDefault.AllAtOnce

```

### 3-3. AWS shell script

```bash
#!/bin/bash

echo "[DEPLOY] 시작"

# 백업
mkdir -p ~/backup/prod
cp ~/deploy/prod/app.jar ~/backup/prod/app.jar || true

# 종료
pkill -f "java.*8080" || true

# 복사
cp ~/artifacts/backend/*.jar ~/deploy/prod/app.jar

# 실행
nohup java -jar ~/deploy/prod/app.jar --server.port=8080 &

# Health Check
sleep 5
curl -s http://localhost:8080/actuator/health | grep '"status":"UP"' || {
  echo "[FAIL] 롤백 수행"
  cp ~/backup/prod/app.jar ~/deploy/prod/app.jar
  nohup java -jar ~/deploy/prod/app.jar --server.port=8080 &
}

```

### 3-4. GCP shell script

```bash
#!/bin/bash

echo "[AI DEPLOY] 시작"

pkill -f "uvicorn.*5000" || true
cp ~/artifacts/ai/main.py ~/deploy/prod/main.py

nohup uvicorn ~/deploy/prod/main.py:app --port 5000 --host 0.0.0.0 &

# Health Check
for i in {1..18}; do
  STATUS=$(curl -s http://localhost:5000/status | jq -r '.status')
  [[ "$STATUS" == "ready" ]] && exit 0
  sleep 5
done

echo "[FAIL] AI 롤백 시작"
cp ~/backup/prod/main.py ~/deploy/prod/main.py
nohup uvicorn ~/deploy/prod/main.py:app --port 5000 --host 0.0.0.0 &

```

### 3-5. CodeDeploy 설정

| 항목 | 설정 |
| --- | --- |
| Application Name | `my-app` |
| Deployment Group | `dev-group`, `prod-group` |
| Deployment Config | `CodeDeployDefault.AllAtOnce` |
| Trigger | `release/*` 자동 / `main` 수동 |
| appspec.yml | zip 압축 + deploy script 위치 정의 |

### 3-6. ALB 설정

| 항목 | 설정 |
| --- | --- |
| Listener | 80포트 |
| Rule | `/dev/* → dev-blue-tg`, `/prod/* → prod-blue-tg` |
| Target Group | blue, green 각각 존재 |
| 전환 조건 | green TG에 배포 완료 + Health Check 성공 시 스왑 |
| 롤백 조건 | green TG 실패 시 이전 blue TG 유지 |