# 1. CD

## 1-1. CD 도입의 필요성

본 프로젝트는 부트캠프 수강생 전용 커뮤니티 플랫폼이다. 프론트엔드는 Next.js, 백엔드는 Spring Boot, AI 기능은 FastAPI 기반으로 구성되어 있다. 프론트와 백엔드, AI는 각기 다른 개발자가 병렬로 작업하며, 기능 단위 PR 및 머지가 매일 발생한다.

기존에는 GitHub Actions로 CI 파이프라인은 자동화되었으나, 배포는 수동으로 이루어져 여러 문제가 발생하였다:

- 수동 복사 및 명령어 실행 중 누락 또는 오류 발생
- QA 테스트 이후에도 반영이 지연되어 피드백 루프가 길어짐
- 배포 이력 추적 어려움으로 운영 혼선 유발
- 운영 서버에 직접 접속이 필요하여 보안 리스크 존재

## 1-2. CD 도입의 기대 효과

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

## 1-3. CD 도구 선택 - **GitHub Actions + AWS CodeDeploy + ALB**

이 조합은 다음과 같은 이유로 채택했다:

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

## 🔧 2-1. CD 배포 전략 – 서비스별 배포 방식

| 구분 | 프론트/백엔드 (AWS) | AI 서버 (GCP) |
| --- | --- | --- |
| 배포 전략 | Blue-Green | Rolling |
| 인프라 | EC2 + ALB + CodeDeploy | GCP Compute Engine |
| 유지 인스턴스 수 | 1개 기본 + 배포 중 2개 (일시) | 항상 1개 |
| 배포 중단 여부 | 무중단 | 일시적 중단 가능 |
| 배포 목적 | 실시간 서비스 보호, 고가용성 | 실험 반복, 비용 최적화 |
| 롤백 방식 | ALB 스왑 취소, green 제거 | 백업 main.py 복원 |

### **📦 [1] 프론트엔드(Next.js) & 백엔드(Spring Boot) – AWS 기반 Blue-Green 배포**

| 항목 | 내용 |
| --- | --- |
| 배포 방식 | Blue-Green |
| 인프라 구성 | ALB + Auto Scaling Group + EC2 |
| 대상 서비스 | 프론트엔드 (Next.js), 백엔드 (Spring Boot) |
| 구성 방식 | 두 개의 Target Group (blue, green)을 활용 |
| 인스턴스 수 | 기본 1개 유지, 배포 시 green 인스턴스 생성 후 전환 |
| 롤백 방식 | green 인스턴스 헬스체크 실패 시 blue 유지, green 제거 |
| 배포 도구 | GitHub Actions + AWS CodeDeploy |

선택 이유

1. **자주 배포되는 구조**
    - 프론트, 백엔드 모두 기능 단위 PR이 매일 발생
    - release/* 브랜치 기준 배포가 매일 이뤄지는 상황
2. **무중단 배포가 개발 효율을 높인다**
    - 기존 인스턴스를 유지한 채 새로운 green 인스턴스에 배포 및 헬스체크
    - 문제가 없을 시에만 ALB 트래픽을 green으로 스위칭 → 즉시 롤백 가능
3. **사용자 경험 보호**
    - 커뮤니티 플랫폼은 학습, 소통, 알림 등 **실시간 사용성이 높음**
    - 잠깐의 다운타임도 사용자 불편으로 직결되기 때문에 **무중단 배포 필수**
4. **전체 안정성 확보**
    - green에서 문제가 생겨도 blue를 유지하여 서비스 영향 없음
    - Spring Boot 백엔드가 AI 서버와의 연동 중간다리 역할이므로, **배포 전 안정성 확인 중요**

### **⚙️ [2] AI 서버(FastAPI) – GCP 기반 Rolling 배포**

| 항목 | 내용 |
| --- | --- |
| 배포 방식 | Rolling |
| 인프라 구성 | GCP Compute Engine (GPU) |
| 대상 서비스 | AI 모듈 (FastAPI 기반) |
| 인스턴스 수 | 항상 1개 (단일 운영) |
| 롤백 방식 | 배포 실패 시 백업된 main.py로 롤백 및 재기동 |
| 배포 도구 | GitHub Actions + Shell Script |

선택 이유

1. **GPU 비용 절감**
    - GCP GPU 인스턴스는 시간당 요금이 높음
    - Blue-Green 방식처럼 2개 인스턴스를 유지하면 **비용이 비효율적**
    - Rolling 방식으로 **단일 인스턴스 유지**하며 경제성 확보
2. **서비스 구조 특성**
    - FastAPI는 실시간 사용자 응답보다는 **경량 inference API 호출**이 주 목적
    - 요청량이 제한적이고, 잠깐의 응답 지연도 허용 가능한 환경
    - 구조적으로 **단일 운영과 Rolling 배포에 적합**
3. **배포 실패 시 자동 복구 지원**
    - `/status` 응답을 90초 동안 polling하여 상태 확인
    - 실패 시 기존 `main.py` 복원 및 재기동 → 자동 롤백 구성

## 2-2. CD 다이어그램

### 📌 전체 아키텍처 구성도
![docker0422-2, 3단계 drawio (1)](https://github.com/user-attachments/assets/31f76285-96f9-40d1-bfcc-6429d5f17dfb)

### 📌 CD 파이프라인 다이어그램
<img width="895" alt="최종 CD pipeline" src="https://github.com/user-attachments/assets/b5e7af82-2c77-447b-ab0b-05d1dd0e43a4" />


## 2-3.  롤백 전략

### **📦 [1] FE & BE (AWS 기반) – Blue-Green 배포**

- 배포 대상: Next.js 프론트엔드, Spring Boot 백엔드
- 배포 인프라: AWS EC2, ALB, Auto Scaling Group, CodeDeploy
- 배포 전략: **Blue-Green**
    - 기존 인스턴스(Blue)를 유지하면서 새 인스턴스(Green)에 코드 배포
    - Green 인스턴스에서 Health Check 통과 시 ALB 트래픽 전환
    - 전환 후 기존 Blue 인스턴스 종료 (단시간 2개 인스턴스 유지)
- 장점:
    - 무중단 배포 가능
    - 배포 실패 시 즉시 롤백 가능
    - 서비스 사용자 체감 없음
- 유의사항:
    - 배포 시점에 **Blue + Green 일시적으로 2개 인스턴스 존재**
    - 비용 최적화를 위해 전환 직후 **즉시 Blue 종료**

**✅ Health Check 기준**

| 서비스 | 엔드포인트 | 조건 |
| --- | --- | --- |
| FE (Next.js) | `/api/health` | 5초 이내, HTTP 200 |
| BE (Spring Boot) | `/actuator/health` | "status":"UP" 포함, 5초 이내 |

**🔄 롤백 절차 요약**

```bash
1. Green 배포 후 Health Check 수행
2. 실패 시 → ALB 스왑 중단
3. Green 인스턴스 제거
4. Blue 유지 → 서비스 복구
```

### **⚙️ [2] AI 서비스 (GCP 기반) – Rolling 배포**

- 배포 대상: FastAPI 기반 AI 기능 (예: 유튜브 요약, 챗봇 등)
- 배포 인프라: GCP Compute Engine (GPU), 단일 인스턴스 운영
- 배포 전략: **Rolling**
    - 기존 인스턴스를 종료하고 새 코드를 덮어쓰기 후 재실행
    - 최대 90초간 `/status` polling을 통해 배포 성공 여부 확인
    - 실패 시 이전 백업 버전으로 롤백
- 선택 이유:
    - GPU 인스턴스는 단가가 높아 **Blue-Green처럼 2개 유지 시 비용 과다**
    - 트래픽이 적고 실험이 빈번한 구조 → **단일 인스턴스 Rolling이 유리**
- 한계:
    - 배포 중 수 초간 서비스 중단 가능
    - Health Check 실패 시 수동보다 빠른 자동 롤백 구성 필요

**✅ Health Check 기준**

| 서비스 | 엔드포인트 | 조건 |
| --- | --- | --- |
| AI (FastAPI) | `/status` | 응답: `{"status": "ready"}`, 최대 90초 대기 |

**🔄 롤백 절차 요약**

```bash
bash
복사편집
1. FastAPI 배포 후 /status polling (최대 90초)
2. 실패 시 → 백업된 main.py 복구
3. 서비스 재기동

```

## 2-4. 모니터링 전략 (AWS: CloudWatch, GCP: Cloud Logging)

| 항목 | FE / BE (AWS) | AI (GCP) |
| --- | --- | --- |
| 로그 수집 | CloudWatch Logs | GCP Cloud Logging |
| 메트릭 분석 | CloudWatch Metrics | Cloud Monitoring |
| 시각화 도구 | Grafana (CloudWatch 연동) | Grafana (GCP Plugin 연동) |
| 알람 연동 | Discord Webhook | Discord Webhook |
| 로그 저장 | S3 업로드, 7일 만료 | GCP 내부 저장 또는 export 가능 |
| 롤백 트리거 | Health Check 실패, 오류 로그 | `/status` 실패, Traceback 발생 |

### **📦** [1] 프론트엔드 & 백엔드 (FE/BE) – **AWS 기반 모니터링**

📦 CloudWatch Logs & Metrics 설정

| 항목 | 설정 내용 |
| --- | --- |
| 수집 대상 | EC2 인스턴스 내 FE (`.next/out`) / BE (`app.jar`) 로그 (`/var/log`, `nohup.out`) |
| 로그 그룹 | `/cd/dev/frontend`, `/cd/prod/backend` 등 환경별 구분 |
| 메트릭 수집 | CPU 사용률, 메모리 사용률, 네트워크 트래픽, 요청 수, 5xx 에러 비율 등 |
| 필터 키워드 | `ERROR`, `Exception`, `Traceback`, `500`, `timeout`, `ConnectionRefused` 등 |
| 알람 조건 | - CPU > 85% |
- 5xx 응답률 > 5%
- 로그에 오류 패턴 탐지 시 알림 트리거 |

📊 Grafana 대시보드 연동 (CloudWatch 기반)

| 항목 | 설정 |
| --- | --- |
| 데이터 소스 | AWS CloudWatch Plugin (IAM Role or Access Key 사용) |
| 주요 패널 | 요청 수, 평균 응답 시간, 에러 로그 추이, CPU/Memory 사용률 |
| 환경 변수 구분 | `env=dev/prod`, `service=frontend/backend` |
| 갱신 주기 | 1분 단위 실시간 갱신 |
| Alert Rule | 알람 조건 만족 시 Discord 연동 Webhook 호출 |

📣 Discord 알림 트리거 시나리오 (FE/BE)

- ✅ 배포 성공 (`CodeDeploy 완료`)
- ❌ Health Check 실패
- 🚨 에러 로그 탐지 (`500`, `Exception`, `ConnectionRefused`)
- 🔁 롤백 수행 결과

```json
{
  "content": "🚨 [CD 알림] 백엔드 서비스 에러 발생\n🕓 시각: 2025-04-23 15:42\n📂 로그: s3://log-bucket/backend_logs/2025-04-23.log"
}
```

🗂 S3 로그 업로드 및 수명 주기 관리

| 항목 | 설정 |
| --- | --- |
| 로그 저장 위치 | `s3://log-bucket/backend_logs`, `frontend_logs` 등 |
| 자동 삭제 정책 | Lifecycle Rule로 30**일 후 자동 만료** 설정 |
| 업로드 트리거 | CodeDeploy hook 또는 cron script로 자동 업로드 |

### **⚙️** [2] AI 서비스 (FastAPI) – **GCP 기반 모니터링**

🔧 GCP Cloud Logging 설정

| 항목 | 설명 |
| --- | --- |
| 수집 대상 | GCP Compute Engine 내 FastAPI 로그 (`/var/log`, uvicorn stdout 등) |
| 로그 포워딩 방식 | GCP Logging에서 Stackdriver Logs → **Grafana Cloud Logging Plugin** 연동 |
| 로그 레벨 필터링 | `ERROR`, `Traceback`, `RuntimeError`, `InferenceTimeout` 등 |
| 롤백 조건 감지 | `/status` polling 실패, 로그 기반 오류 발생 감지 시 즉시 롤백 트리거 |

📊 Grafana 대시보드 연동 (GCP 기반)

| 항목 | 설정 |
| --- | --- |
| 데이터 소스 | GCP Stackdriver Logging Plugin or Cloud Monitoring API |
| 주요 패널 | 상태 응답률, 추론 성공률, CPU/GPU 사용률, 처리 시간 |
| 환경 구분 | `env=prod`, `service=ai` 선택 가능 |
| 갱신 주기 | 최대 1분 간격 polling 기반 시각화 |
| Alert Rule | `/status` 응답 `"ready"` 실패 시 알람 발생 |

📣 Discord 알림 트리거 시나리오 (AI)

- ✅ AI 서비스 기동 완료
- ❌ `/status` polling 실패
- 🚨 FastAPI 내부 오류 (e.g., Traceback 발생)
- 🔁 롤백 스크립트 실행 결과

```json
{
  "content": "❌ [AI 롤백] FastAPI 서비스가 정상 기동되지 않았습니다.\n⏱ Health Check 실패로 main.py 롤백 수행\n🔄 복원 완료 여부 확인 필요"
}
```

# 3. CD 파이프라인 구성 명세

## 3-1. 환경 구성

| 항목 | FE / BE (AWS) | AI (GCP) |
| --- | --- | --- |
| 서버 접근 방식 | EC2 (PEM Key 기반 SSH) | GCP Compute Engine (gcloud CLI or SSH) |
| 시크릿 관리 | GitHub Secrets (`AWS_SSH_KEY`, `SERVER_IP`) | GitHub Secrets (`GCP_SSH_KEY`, `GCP_INSTANCE_NAME`) |
| 환경변수 관리 | `.env` 미리 서버 배포 (artifact 포함 X) | 동일 방식, `.env` 직접 업로드 |

## 3-2. GitHub Actions CD YAML 구성

```yaml
yaml
복사편집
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

      - name: Create Deployment (CodeDeploy)
        run: |
          aws deploy create-deployment \
            --application-name my-app \
            --deployment-group-name dev-group \
            --s3-location bucket=my-cd-bucket,key=dev/dev.zip,bundleType=zip \
            --deployment-config-name CodeDeployDefault.AllAtOnce

```

- **trigger**: `release/*` → 자동, `main` → 수동
- AWS CodeDeploy와 연동하여 Blue-Green 배포 실행

## 3-3. AWS 배포 Shell Script (FE/BE: EC2)

```bash
bash
복사편집
#!/bin/bash

echo "[DEPLOY] 시작"

# 백업
mkdir -p ~/backup/prod
cp ~/deploy/prod/app.jar ~/backup/prod/app.jar || true

# 기존 프로세스 종료
pkill -f "java.*8080" || true

# 새 버전 복사
cp ~/artifacts/backend/*.jar ~/deploy/prod/app.jar

# 재기동
nohup java -jar ~/deploy/prod/app.jar --server.port=8080 &

# Health Check
sleep 5
curl -s http://localhost:8080/actuator/health | grep '"status":"UP"' || {
  echo "[FAIL] 롤백 수행"
  cp ~/backup/prod/app.jar ~/deploy/prod/app.jar
  nohup java -jar ~/deploy/prod/app.jar --server.port=8080 &
}

```

- Health Check 실패 시 → 백업된 버전으로 롤백
- `/actuator/health` 기준 `"status":"UP"` 확인

## 3-4. GCP 배포 Shell Script (AI: FastAPI)

```bash
bash
복사편집
#!/bin/bash

echo "[AI DEPLOY] 시작"

# 기존 프로세스 종료
pkill -f "uvicorn.*5000" || true

# 새 버전 복사
cp ~/artifacts/ai/main.py ~/deploy/prod/main.py

# 재기동
nohup uvicorn ~/deploy/prod/main.py:app --port 5000 --host 0.0.0.0 &

# Health Check (최대 90초 polling)
for i in {1..18}; do
  STATUS=$(curl -s http://localhost:5000/status | jq -r '.status')
  [[ "$STATUS" == "ready" ]] && exit 0
  sleep 5
done

# 실패 시 롤백
echo "[FAIL] AI 롤백 시작"
cp ~/backup/prod/main.py ~/deploy/prod/main.py
nohup uvicorn ~/deploy/prod/main.py:app --port 5000 --host 0.0.0.0 &

```

- `/status` 기준 `"ready"` 응답 받아야 배포 성공
- 실패 시 main.py 백업본으로 복구

## 3-5. AWS CodeDeploy 설정 (FE/BE 전용)

| 항목 | 설정 내용 |
| --- | --- |
| Application Name | `my-app` |
| Deployment Group | `dev-group`, `prod-group` |
| Deployment Config | `CodeDeployDefault.AllAtOnce` |
| Trigger 기준 | `release/*` 자동 / `main` 수동 승인 |
| appspec.yml 역할 | S3에서 zip 다운로드 후, 지정된 스크립트 실행 경로 설정 |
- `hooks:`에 `BeforeInstall`, `AfterInstall`, `ApplicationStart` 등 정의 가능

## 3-6. ALB 설정 (Blue-Green 배포용)

| 항목 | 설정 |
| --- | --- |
| Listener | HTTP 80 포트 |
| Routing Rule | `/dev/*` → dev-blue-tg, `/prod/*` → prod-blue-tg |
| Target Group 구성 | Blue, Green Target Group 별도 구성 |
| 트래픽 전환 조건 | Green TG에 헬스체크 통과 시 ALB 스왑 |
| 롤백 조건 | Green TG 실패 시 Blue TG 유지 및 Green 제거 |