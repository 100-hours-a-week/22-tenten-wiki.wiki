# 1. CD

### 1-1. CD 도입의 필요성

 본 프로젝트는 **부트캠프 수강생 전용 커뮤니티 플랫폼**으로, 프론트엔드는 **Next.js**, 백엔드는 **Spring Boot**, AI 기능은 **FastAPI** 기반으로 구성되어 있다. 프론트엔드 / 백엔드 / AI 모듈은 서로 다른 개발자가 병렬적으로 개발하고 있으며, **feature 단위 PR과 merge가 거의 매일 이루어진다.**

 현재 GitHub Actions 기반으로 **CI(Coding → Testing → Build)** 파이프라인은 자동화되어 있으나, **배포는 수동으로 진행**되고 있어 다음과 같은 문제점이 발생한다:

- 수동 배포에 따른 **누락/오류 위험**
- QA 반영 지연 → **사용자 피드백 루프 지연**
- 배포 이력 추적 어려움 → **운영 혼선**
- 운영 서버에 **직접 접근 필요** → 보안 리스크 증가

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

### 1-3. CD 도구 선택

### **GitHub Actions** 채택

다음과 같은 이유로 Github Actions를 채택했다.

1. **기존 CI와의 연계성 극대화**

- 이미 GitHub Actions로 **CI 파이프라인(빌드, 테스트, 정적 분석 등)을 구성**하고 있음.
- 같은 도구 내에서 **CI → CD로 자연스럽게 연장** 가능 → **구성 관리 일원화**
- 별도의 파이프라인 도구나 외부 CI/CD 서버 없이, **워크플로우 연결만으로 전체 릴리즈 프로세스 완성** 가능.

 2. **설치 및 운영 부담 없음**

- Jenkins, GitLab CI, Spinnaker 등은 자체 서버나 runner 설정 필요 → 운영 인력/비용 소요
- GitHub Actions는 **GitHub 저장소와 완전히 통합된 클라우드 기반 솔루션** → 별도 인프라 불필요
- **퍼블릭 저장소는 매월 2,000분 무료** 제공 → 비용 효율적

3. **GitHub 기반 DevOps 문화와의 통합성**

- PR → 리뷰 → Merge → CI/CD 배포 → GitHub Release까지 
**전체 개발 라이프사이클을 GitHub 내에서 처리 가능**
- GitHub Secrets를 통한 **배포용 시크릿 관리도 내부적으로 제공** → 운영 보안성 향상

# 2. CD 파이프라인 설계

### 2-1. CD 배포 전략 - Rolling 배포

 본 프로젝트는 소규모 팀에서 빠르게 기능을 개발하고 배포해야 하는 **커뮤니티 플랫폼**으로, 
다음과 같은 특성으로 인해 **Rolling 배포 전략**이 가장 현실적이고 적합하다.

1. 단일 인프라 운영 구조

| 항목 | 내용 |
| --- | --- |
| **VM 기반 단일 서버 구성** | 각 서비스(FE, BE, AI)는 AWS EC2 혹은 GCP VM 내에서 단일 인스턴스로 실행 중 |
| **Blue-Green 불가** | 동일한 서비스를 이중화하여 운영하는 Blue-Green 전략은 **비용 부담 및 인프라 구성 난이도**로 인해 현실적으로 어렵다 |
| **서비스 중단 없이 점진적 교체 가능** | 포트 기반 분리(dev/prod)와 프로세스 교체 방식을 통해 **서비스 중단 없이 배포가 가능** |

2. 빠른 배포-실험 루프

| 항목 | 내용 |
| --- | --- |
| **AI 기능 반복 개선** | 유튜브 요약, 챗봇 등의 AI 기능은 빠르게 실험하고 결과를 확인해야 하므로, **빠른 배포 루프**가 필요 |
| **기능 테스트 후 QA 확인 → prod 전환** | release 브랜치에 머지되면 즉시 dev에 배포되어 QA가 확인 후, main 브랜치에 머지함으로써 **검증된 기능만 운영에 적용** |

3. 작은 팀, 단순한 구조에 최적화

| 항목 | 내용 |
| --- | --- |
| **소규모 팀** | 운영 인력이 적고 인프라 관리 자동화가 중요함 |
| **복잡한 배포 전략 부담** | Canary나 Blue-Green에 필요한 라우팅 설정, <br>로드밸런서 구성은 부담이 크므로 Shell Script + Rolling 방식이 효율적 |

### 2-2. CD 파이프라인 다이어그램

<img width="665" alt="CD pipeline" src="https://github.com/user-attachments/assets/577975c5-1afe-40b7-af7a-4445314010c9" />


CD 파이프라인 단계 구성

| 단계 | 설명 |
| --- | --- |
| **1. 배포 트리거** | `release/*` 브랜치 → dev 배포 (자동)<br>`main` 브랜치 → prod 배포 (수동 승인 후) |
| **2. CI 산출물 다운로드** | `frontend/.next/out`, `app.jar`, `main.py` 등 아티팩트 복사 |
| **3. SSH 접속** | 대상 서버(EC2/GCP)에 SSH 접속 |
| **4. 기존 프로세스 종료** | 현재 실행 중인 프로세스를 포트 기반으로 종료 |
| **5. 새 버전 복사 및 실행** | 아티팩트를 대상 경로로 복사한 후 실행 |
| **6. Health Check** (prod만) | 정상 응답 확인 |
| **7. 실패 시 롤백** | 백업 아티팩트 복원 및 재실행 |

### 2-3.  모니터링 및 롤백 전략

 자동 배포 후에는 각 서비스의 헬스체크 엔드포인트를 통해 정상 동작 여부를 실시간으로 확인한다.
문제가 감지되면 백업된 파일을 활용해 수초 내에 자동으로 롤백되며, 알림 연동도 가능해 운영 안정성을 높인다.

**📡 Health Check**

| 구성 | 헬스체크 대상 | 체크 방식 |
| --- | --- | --- |
| **Frontend** (Next.js) | `/health` endpoint | `curl -s localhost:3000/health` |
| **Backend** (Spring Boot) | `/actuator/health` | `curl -s localhost:8080/actuator/health | grep '"status":"UP"'` |
| **AI Module** (FastAPI) | `/ping`또는 `/status` | `curl -s http://localhost:5000/status | jq .status` |

**🔄 롤백 절차**

1. 배포 전, 현재 실행 중인 파일을 `~/backup/prod/`에 복사
2. 헬스체크 실패 시 즉시 롤백
    - AI의 경우 최대 90초 간 polling 후에도 `status ≠ ready`일 경우 롤백
    - 각 서비스별 체크 기준은 아래와 같다
    
    ```tsx
    ♻️ Rollback 조건:
    
    FE:
    - GET /api/health 에 5초 내 응답 없거나
    - HTTP status code ≠ 200일 경우
    
    BE:
    - GET /actuator/health 응답 중 "status":"UP" 문자열이 없을 경우
    - 5초 내 응답 없을 경우
    
    AI:
    - GET /status 응답이 "status":"ready"가 아닐 경우
    - 최대 90초 동안 polling했음에도 준비되지 않았을 경우
    ```
    
3. 롤백 성공 여부도 로그로 남기고 Discord 알림 연동 

### 2-4. 배포 후 QA

 배포가 완료되면 서비스가 자동으로 실행되며, QA 담당자가 실제 접속하여 기능을 점검할 수 있다.
dev에서의 확인을 기반으로 prod까지 이어지는 QA 루프가 파이프라인 내에서 자연스럽게 완성된다.

| **단계** | **설명** |
| --- | --- |
| **1. dev 자동 배포** | `release/*` 브랜치 머지 시, dev 서버(포트 3001/8081/5001 등)에 자동 배포 진행 |
| **2. 사이트 자동 실행** | GitHub Actions를 통해 FE/BE/AI 서비스가 자동으로 실행되어 사이트가 즉시 띄워짐 |
| **3. 기능 확인 (dev)** | QA 담당자 또는 개발자가 브라우저를 통해 접속하여 기능 정상 동작 여부 확인 |
| **4. 점검 항목** | UI 반영 상태, API 응답 정상 여부, 오류 발생 여부 등을 실시간으로 점검 |
| **5. 피드백 대응** | 이상 발생 시 → 소스 수정 후 재배포정상일 경우 → 운영 배포 절차로 전환 |
| **6. prod 수동 배포** | `main` 브랜치 머지 후 수동 승인 절차 + Health Check를 통해 prod에 배포 (포트 3000/8080/5000) |
| **7. 기능 확인 (prod)** | 운영 환경에서도 QA 담당자가 접속하여 실제 사용자와 동일한 조건에서 기능 검수 |
| **8. QA 루프 완성** | dev → QA 확인 → 피드백 반영 → prod 반영까지의 루프가 파이프라인 내에서 자동화됨 |

### 2-5. 로그 모니터링 및 알림 전략

 배포 이후에도 서비스 상태를 주기적으로 감시하고, 로그 파일은 장기 보관을 위해 S3에 저장하며, 이상 징후는 Discord 알림으로 실시간 대응할 수 있도록 설정하였다.

 S3에 저장된 로그는 **7일 단위 자동 삭제 정책(Lifecycle Rule)**을 통해 불필요한 저장 비용을 방지한다.

| 항목 | 내용 |
| --- | --- |
| **모니터링 대상** | FE/BE/AI 서버의 실행 로그 및 Health Check 응답 로그 |
| **로그 수집 방식** | `nohup.out`, `journalctl`, 또는 서비스별 로그 파일 경로 |
| **이상 패턴 탐지 기준** | `500`, `Exception`, `ERROR`, `Traceback`, `ConnectionRefused`, `timeout` 등 |
| **자동화 도구** | `bash + AWS CLI + crontab + curl` 조합 |
| **알림 방식** | Discord Webhook을 활용한 실시간 알림 |
| **로그 보관 방식** | 에러 발생 시 로그 파일을 S3 버킷에 업로드 (`logs/2025-04-21/backend.log` 등) |
| **보관 주기 정책** | S3 Lifecycle Rule로 **7일 후 자동 삭제** 설정 |
| **주기 실행 방식** | 5분 단위로 쉘 스크립트를 crontab에 등록하여 실행 |

```bash
#!/bin/bash

LOG_FILE="/home/user/deploy/prod/backend/nohup.out"
TIMESTAMP=$(date "+%Y-%m-%d_%H-%M-%S")
TMP_FILE="/tmp/error_$TIMESTAMP.log"
S3_BUCKET="s3://your-cd-log-bucket"
DISCORD_WEBHOOK_URL="https://discord.com/api/webhooks/WEBHOOK_ID/WEBHOOK_TOKEN"

# 필터링 기준
ERROR_KEYWORDS="Exception|ERROR|Traceback|ConnectionRefused|timeout| 500"

# 에러 탐지
if grep -E "$ERROR_KEYWORDS" "$LOG_FILE" > "$TMP_FILE"; then
  # 1. 로그 S3 업로드
  aws s3 cp "$TMP_FILE" "$S3_BUCKET/backend_logs/error_$TIMESTAMP.log"

  # 2. Discord 알림 전송
  curl -X POST -H "Content-Type: application/json" \
  -d "{\"content\":\"🚨 BE 서버 에러 감지됨 - 로그 업로드 완료 ($TIMESTAMP)\n$S3_BUCKET/backend_logs/error_$TIMESTAMP.log\"}" \
  "$DISCORD_WEBHOOK_URL"
fi

# 임시 파일 제거
rm -f "$TMP_FILE"
```

S3 자동 삭제 설정 (7일 후 삭제)
- AWS 콘솔 → S3 버킷 → **Management** 탭 → **Lifecycle rules** 추가


# 3. CD 파이프라인 구성 명세

### 3-1. 환경 구성 및 시크릿 관리

| 항목 | 방식 |
| --- | --- |
| **서버 접근** | SSH (EC2: PEM 키, GCP: 서비스 계정 + `gcloud compute ssh`) |
| **시크릿 관리** | GitHub Secrets에 저장예: `AWS_SSH_KEY`, `GCP_SA_KEY`, `SERVER_IP` 등 |
| **환경 설정 파일** | `.env`는 서버 내부에 미리 설정 (artifact 포함하지 않음) |

### 3-2. Github Actions CD yaml

```yaml
name: CD Pipeline

on:
  push:
    branches:
      - 'release/**'
      - main
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      # 1. Checkout + Artifact
      - name: Checkout
        uses: actions/checkout@v3

      - name: Download FE Artifact
        uses: actions/download-artifact@v3
        with:
          name: frontend-nextjs
          path: ./artifacts/frontend

      - name: Download BE Artifact
        uses: actions/download-artifact@v3
        with:
          name: backend-jar
          path: ./artifacts/backend

      - name: Download AI Artifact
        uses: actions/download-artifact@v3
        with:
          name: ai-script
          path: ./artifacts/ai

      # 2. AWS EC2 배포 (FE, BE)
      - name: Deploy to AWS EC2 (FE/BE)
        env:
          SSH_KEY: ${{ secrets.AWS_SSH_KEY }}
          SERVER: ${{ secrets.AWS_SERVER_IP }}
        run: |
          echo "$SSH_KEY" > key.pem
          chmod 600 key.pem

          if [[ "${GITHUB_REF##*/}" == main ]]; then
            echo "🔐 Deploying to PROD"
            scp -i key.pem -r ./artifacts/* user@$SERVER:/home/user/artifacts/
            ssh -i key.pem user@$SERVER 'bash ~/scripts/deploy_prod.sh'
          else
            echo "🚀 Deploying to DEV"
            scp -i key.pem -r ./artifacts/* user@$SERVER:/home/user/artifacts/
            ssh -i key.pem user@$SERVER 'bash ~/scripts/deploy_dev.sh'
          fi

      # 3. GCP AI 배포
      - name: Deploy to GCP (AI)
        env:
          GCP_INSTANCE: ${{ secrets.GCP_INSTANCE }}
          GCP_ZONE: ${{ secrets.GCP_ZONE }}
        run: |
          echo "📡 Deploying AI to GCP..."

          if [[ "${GITHUB_REF##*/}" == main ]]; then
            echo "🔐 Deploying to PROD"
            gcloud compute scp ./artifacts/ai/main.py $GCP_INSTANCE:~/artifacts/ai --zone $GCP_ZONE
            gcloud compute ssh $GCP_INSTANCE --zone $GCP_ZONE --command "bash ~/scripts/deploy_ai_prod.sh"
          else
            echo "🚀 Deploying to DEV"
            gcloud compute scp ./artifacts/ai/main.py $GCP_INSTANCE:~/artifacts/ai --zone $GCP_ZONE
            gcloud compute ssh $GCP_INSTANCE --zone $GCP_ZONE --command "bash ~/scripts/deploy_ai_dev.sh"
          fi

```

### 3-3. AWS shell script

📁 `deploy_dev.sh` (AWS EC2 - FE/BE 개발용)

```bash
#!/bin/bash

echo "🔄 [AWS DEV] FE/BE 배포 시작"

# ✅ 1. 기존 프로세스 종료 (BE만)
pkill -f "java.*8081" || true

# ✅ 2. 디렉토리 생성
mkdir -p ~/deploy/dev/backend
mkdir -p /var/www/dev-frontend

# ✅ 3. 아티팩트 복사
cp ~/artifacts/backend/*.jar ~/deploy/dev/backend/app.jar
cp -r ~/artifacts/frontend/out/* /var/www/dev-frontend/

# ✅ 4. BE 실행
nohup java -jar ~/deploy/dev/backend/app.jar --server.port=8081 &

echo "✅ [DEV] FE 복사 완료 (정적 파일) / BE 실행 완료"

```

📁 `deploy_prod.sh` (AWS EC2 - FE/BE 운영용 + 롤백)

```bash
#!/bin/bash

echo "🔄 [AWS PROD] FE/BE 배포 시작"

# ✅ 1. 백업
mkdir -p ~/backup/prod/{frontend,backend}
cp -r /var/www/prod-frontend/* ~/backup/prod/frontend/
cp ~/deploy/prod/backend/app.jar ~/backup/prod/backend/app.jar || true

# ✅ 2. 기존 프로세스 종료 (BE만)
pkill -f "java.*8080" || true

# ✅ 3. 복사
mkdir -p /var/www/prod-frontend
mkdir -p ~/deploy/prod/backend
cp -r ~/artifacts/frontend/out/* /var/www/prod-frontend/
cp ~/artifacts/backend/*.jar ~/deploy/prod/backend/app.jar

# ✅ 4. BE 실행
nohup java -jar ~/deploy/prod/backend/app.jar --server.port=8080 &

# ✅ 5. Health Check (BE만)
sleep 5
BE=$(curl -s http://localhost:8080/actuator/health | grep '"status":"UP"')

if [[ -n "$BE" ]]; then
  echo "✅ BE 배포 성공"
else
  echo "❌ BE 실패 - 롤백 시작"

  # FE 롤백
  cp -r ~/backup/prod/frontend/* /var/www/prod-frontend/

  # BE 롤백
  cp ~/backup/prod/backend/app.jar ~/deploy/prod/backend/app.jar
  nohup java -jar ~/deploy/prod/backend/app.jar --server.port=8080 &

  echo "🔁 롤백 완료"
fi

```

### 3-4. GCP shell script

📁 `deploy_ai_dev.sh` (GCP - AI 개발용)

```bash
#!/bin/bash

echo "🔄 [GCP DEV] AI 배포 시작"

# 종료
pkill -f "uvicorn.*5001" || true

# 복사
mkdir -p ~/deploy/dev/ai
cp ~/artifacts/ai/main.py ~/deploy/dev/ai/main.py

# 실행
nohup uvicorn ~/deploy/dev/ai/main.py:app --port 5001 --host 0.0.0.0 &

echo "✅ [GCP DEV] AI 배포 완료"
```

📁 `deploy_ai_prod.sh` (GCP - AI 운영용 + 헬스체크 + 롤백)

```bash
#!/bin/bash

echo "🔄 [GCP PROD] AI 배포 시작"

# ✅ 1. 백업
mkdir -p ~/backup/prod/ai
cp ~/deploy/prod/ai/main.py ~/backup/prod/ai/main.py || true

# ✅ 2. 기존 프로세스 종료
pkill -f "uvicorn.*5000" || true

# ✅ 3. 복사
mkdir -p ~/deploy/prod/ai
cp ~/artifacts/ai/main.py ~/deploy/prod/ai/main.py

# ✅ 4. 실행
nohup uvicorn ~/deploy/prod/ai/main.py:app --port 5000 --host 0.0.0.0 &

# ✅ 5. Health Check (/status, 최대 90초 polling)
echo "⏳ Health Check 시작: 최대 90초 대기 중..."
for i in {1..18}; do  # 5초 x 18 = 90초
  STATUS=$(curl -s http://localhost:5000/status | jq -r '.status')
  if [[ "$STATUS" == "ready" ]]; then
    echo "✅ AI 배포 성공 - 상태: $STATUS"
    exit 0
  fi
  sleep 5
done

# ❌ 실패 - 롤백 시작
echo "❌ Health Check 실패 - 롤백 수행 중..."

# ✅ 롤백
cp ~/backup/prod/ai/main.py ~/deploy/prod/ai/main.py
pkill -f "uvicorn.*5000" || true
nohup uvicorn ~/deploy/prod/ai/main.py:app --port 5000 --host 0.0.0.0 &

echo "🔁 롤백 완료"
```