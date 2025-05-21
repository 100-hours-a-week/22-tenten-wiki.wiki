## 1. 프로젝트 개요

**KakaoBase**는 카카오테크 부트캠프 수강생 전용 커뮤니티 플랫폼으로, 초기 MVP 단계에서 안정성과 확장성을 확보하기 위해 클라우드 기반 인프라를 구축하였다. 본 보고서는 초기 설계 당시의 목표와 실제 구축 과정에서의 차이를 분석하고, 그로부터 얻은 교훈을 바탕으로 향후 개선 방향을 제안한다.

## 2. 설계와 구축 간 차이 분석

### 2.1 아키텍처 구성도

**🔹 기존 설계**
![1단계-설계 drawio](https://github.com/user-attachments/assets/0a0506cb-bcb2-4657-a5c8-353c54a15988)

**🔹 실제 구축**
![1단계-구축 drawio](https://github.com/user-attachments/assets/378e20db-97e3-41ea-b6fc-28bf98cefb08)


 본 프로젝트에서는 AWS Route 53에서 도메인을 등록한 후, EC2 인스턴스에 직접 연결하여 서비스를 운영했다. 설계 과정에서는 HTTPS 보안을 적용하기 위해 AWS Certificate Manager(ACM)도 검토했지만, 최종적으로는 **Certbot(Let’s Encrypt)** 기반 인증서를 사용하여 **EC2 내부의 Nginx 서버에 직접 SSL을 적용**했다.

이 선택은 초기 인프라 구조에서 **CloudFront와 같은 CDN을 도입하지 않기로 한 판단과 함께 결정된 것**이었다.

**✅ CDN을 도입하지 않은 이유**

우선, 서비스 초기에는 사용자 수가 제한적이고 트래픽 규모도 작았기 때문에, 고가용성과 전송 속도 개선을 위한 CDN 도입의 실익이 크지 않았다. 정적 자산의 크기 또한 작아 **캐싱 최적화나 엣지 전송의 필요성이 없었으며**, CloudFront 도입은 오히려 과한 구조라고 판단했다.

또한 비용 측면에서도 CloudFront는 트래픽 기반 과금 구조로 되어 있어, 초기에 단일 EC2 인스턴스로 운영하는 소규모 프로젝트에서는 불필요한 비용 부담이 될 수 있었다. **HTTPS 보안을 빠르게 적용하고, 설정을 최소화하면서도 운영 가능한 구조를 우선적으로 확보하는 것이 목적**이었기 때문에, Certbot 기반 구성은 현실적인 대안이었다.

**✅ Certbot 기반 SSL 적용**

ACM은 ALB나 CloudFront에 적용할 경우 매우 효과적이지만, EC2 + Nginx 구성에서는 직접 적용할 수 없기 때문에 적합하지 않았다. 반면 Certbot은 Nginx와 연동이 간편하고, 파일 기반 인증서를 제공하며, 자동 갱신도 지원하여 실질적인 운영 편의성을 제공했다.

결과적으로, **도메인은 Route 53에서 관리하되, 인증은 Certbot을 통해 구성함으로써 비용과 보안, 운영 효율을 모두 만족하는 선택이었다.** 향후 트래픽이 증가하거나 글로벌 사용자 대상 서비스를 고려할 경우에는 CloudFront 도입과 ACM 기반 HTTPS 전환도 유연하게 검토할 수 있다.

### 2.2 EC2 디렉토리 구조 개선

**🔹 기존 설계**

```bash
/home/ubuntu/app/
├── app-prod/
│   ├── be/
│   │   ├── release-0.1.0/
│   │   └── release-0.2.0/
│   └── fe/
├── app-dev/
│   ├── be/
│   └── fe/
└── scripts/
    ├── prod-be-deploy.sh
    └── dev-be-deploy.sh
```

**🔹 실제 구축**

```bash
/home/ubuntu/app/
├── app-prod/
│   ├── be/
│   ├── fe/
│   └── backup/
│       ├── be/
│       └── fe/
├── app-dev/
│   ├── be/
│   ├── fe/
│   └── backup/
│       ├── be/
│       └── fe/
└── scripts/
    ├── prod-be-deploy.sh
    ├── prod-fe-deploy.sh
    ├── dev-be-deploy.sh
    └── dev-fe-deploy.sh
```

**✅ 디렉토리 구조 변경 이유**

 기존 구조에서는 릴리즈 버전별로 `release-0.1.0`, `release-0.2.0` 등 하위 폴더를 생성하여 애플리케이션을 관리했지만, 현재 운영 중인 버전이 어떤 것인지 디렉토리만 보고는 즉시 식별하기 어려운 문제가 있었다. 이러한 불명확성은 운영 안정성 측면에서 취약점이었으며, 특히 문제가 발생했을 때 어느 버전으로 되돌려야 하는지 혼동을 줄 수 있었다.

 이를 해결하기 위해, 새로운 구조에서는 `be/`, `fe/` 디렉토리를 고정 실행 경로로 지정하고 항상 **현재 운영 중인 코드만** 해당 위치에 존재하도록 변경했다. 덕분에 현재 운영 상태를 명확하게 파악할 수 있으며, 운영/개발 환경 간 혼선을 줄일 수 있었다.

 또한 기존 설계에는 롤백이 필요할 경우 직접 release 폴더를 찾아 복사하거나 실행 경로를 바꿔야 하는 등 수작업이 많았고, 이로 인해 실수 가능성이 컸다. 이를 개선하기 위해 현재 구조에서는 `backup/` 디렉토리를 도입하여, 배포 전 기존 `be/`, `fe/` 디렉토리를 자동으로 백업하고, 문제가 발생하면 스크립트를 통해 즉시 복원할 수 있도록 설계되었다.

### 2.3 라우팅 및 포트 전략

**🔹 기존 설계**

```bash
server {
    listen 80;

    location /              → Next.js (prod)      → localhost:3000
    location /dev           → Next.js (dev)       → localhost:3001
    location /api           → Spring Boot (prod)  → localhost:8080
    location /dev-api       → Spring Boot (dev)   → localhost:8081
    location /ai            → FastAPI (prod)      → http://<GCE-IP>:5000
    location /dev-ai        → FastAPI (dev)       → http://<GCE-IP>:5001
}
```

**🔹 실제 구축**

```bash
# 운영 서버 (HTTPS + HTTP2)
server {
    listen 443 ssl http2;
    server_name kakaobase.com www.kakaobase.com;

    location /            → Next.js (prod)       → localhost:3000
    location /api/        → Spring Boot (prod)   → localhost:8080
    location /gcp-ai/     → FastAPI (prod)       → http://<GCE-IP>:8000
}

# HTTP 접속 시 HTTPS로 리디렉션
server {
    listen 80;
    server_name kakaobase.com www.kakaobase.com;
    return 301 https://$host$request_uri;
}

# 개발 서버 (HTTP, 분리 포트)
server {
    listen 81;
    server_name <dev-ec2-ip>;

    location /            → Next.js (dev)       → localhost:3001
    location /api/        → Spring Boot (dev)   → localhost:8081
    location /gcp-ai/     → FastAPI (dev)       → http://<GCE-IP>:8000
}
```

**✅ 라우팅 및 포트 전략 변경 이유**

 기존 Nginx 구성에서는 운영과 개발 환경을 `/dev`, `/dev-api` 등 경로 기반으로 분기했으나, 이 방식은 운영·개발 경계를 명확히 나누기 어렵고 실수로 잘못된 환경에 접근할 위험이 있었다. 실제 서버는 이미 포트로 구분되어 있었기 때문에, 굳이 동일 포트에 여러 경로를 혼합할 필요도 없었다.

 이에 따라 **운영(443)과 개발(81)을 서버 블록과 포트 단위로 명확히 분리**하여 충돌 가능성을 제거하고, 운영 환경에는 Let's Encrypt 인증서를 적용하여 **HTTPS 기반 보안 연결을 기본값으로 설정**했다. 모든 HTTP 요청은 HTTPS로 자동 리디렉션되도록 구성하여 보안성을 강화했다.

 또한, 라우팅 경로도 `/api/`, `/gcp-ai/` 등으로 일관되게 정비하여 유지보수성을 개선했다. 특히 **GCP FastAPI 서버는 dev/prod로 별도 인스턴스를 두지 않고, 단일 서버를 공용으로 사용**하였다. 이는 GPU 인스턴스 비용 절감을 고려한 전략적 선택으로, Nginx에서 요청 경로만 분리하여 공통 인프라를 활용할 수 있도록 설정했다.

 결과적으로 이번 라우팅 전략 변경은 **보안 강화, 환경 분리 명확화, 비용 효율성 확보** 측면에서 실질적인 개선 효과를 가져왔다.

### 2.3 배포 방식

**🔹 기존 설계**

```bash
1. EC2/GCE SSH 접속
2. 로컬에서 Spring/Next.js 빌드
3. SFTP로 JAR, .next, SQL 파일 전송
4. EC2에서 MySQL 수동 복원
5. EC2에서 Spring 실행 (nohup)
6. EC2에서 Next.js 실행
7. GCP GCE에서 FastAPI 실행
8. Nginx 재시작
9. 각 서비스 수동 확인
```

**🔹 실제 구축** 

운영 환경에서는 다음과 같은 구조로 전환하여 배포를 진행했다:

```bash
- Git 기반 코드 배포
- PM2를 통한 백그라운드 프로세스 실행 및 관리
- 환경변수 자동 주입 및 백업 내장
- 서비스별 헬스체크 → 실패 시 롤백 처리
- Spring / Next.js / FastAPI 각 서비스별 별도 deploy 스크립트
```

`prod-be-deploy.sh`

```bash
#!/bin/bash

set -e  # 에러 발생 시 즉시 종료

########################################
# [1] 배포 디렉토리 설정
########################################
BASE_DIR=~/app-prod
BACKUP_DIR=$BASE_DIR/backup/be
BE_DIR=$BASE_DIR/be
REPO_URL="https://github.com/100-hours-a-week/22-tenten-be.git"
BRANCH_NAME="main"  # 필요시 prod 전용 브랜치로 변경

########################################
# [2] 기존 JAR 백업
########################################
echo "[2] 기존 JAR 백업 중..."
mkdir -p "$BACKUP_DIR"
if [ -f "$BE_DIR/build/libs"/*.jar ]; then
    cp "$BE_DIR"/build/libs/*.jar "$BACKUP_DIR"/app.jar.bak
    echo "✅ 기존 JAR 백업 완료"
else
    echo "⚠️ 백업할 JAR이 존재하지 않습니다"
fi

########################################
# [3] Git Clone 및 체크아웃
########################################
echo "[3] 이전 폴더 제거 및 Git Clone..."
rm -rf "$BE_DIR"
git clone "$REPO_URL" "$BE_DIR"
cd "$BE_DIR"
git checkout "$BRANCH_NAME"

########################################
# [4] Gradle 빌드 수행
########################################
echo "[4] Gradle 빌드 수행 중..."
chmod +x ./gradlew
./gradlew bootJar

########################################
# [5] PM2 프로세스 재시작
########################################
echo "[5] PM2 프로세스 중단 및 새로운 JAR 실행..."
pm2 delete kakaobase-back-prod || echo "⚠️ 기존 프로세스 없음"

pm2 start ~/scripts/run-backend-prod.sh --name kakaobase-back-prod
pm2 save

echo "✅ [PROD] 배포 완료"
```

`run-backend-prod.sh`

```bash
#!/bin/bash

########################################
# [0] 환경변수 설정 (PROD)
########################################
export {환경변수}="{값}"
.
.
.

# JAR 실행
JAR_FILE=$(ls build/libs/*.jar | head -n 1)

exec java -jar "$JAR_FILE" --server.port=8080
```

`prod-fe-deploy.sh`

```bash
#!/bin/bash

set -e  # 에러 발생 시 즉시 종료

########################################
# [0] 환경변수 설정
########################################
PORT=3000
HEALTH_URL="http://localhost:$PORT"

export NEXT_PUBLIC_API_URL="https://kakaobase.com/api/"

########################################
# [1] 배포 디렉토리 설정
########################################
BASE_DIR=~/app-prod
BACKUP_DIR="$BASE_DIR"/backup/fe
FE_DIR="$BASE_DIR"/fe
REPO_URL="https://github.com/100-hours-a-week/22-tenten-fe.git"
BRANCH_NAME="main"
DIR_NAME="prod-fe"

########################################
# [2] 기존 FE 백업
########################################
echo "[2] 기존 FE 백업 중..."
mkdir -p "$BACKUP_DIR"
if [ -d "$FE_DIR/$DIR_NAME" ]; then
    TIMESTAMP=$(date +%Y%m%d-%H%M%S)
    sudo cp -r "$FE_DIR/$DIR_NAME" "$BACKUP_DIR/${DIR_NAME}_$TIMESTAMP"
    echo "기존 FE 백업 완료 → ${DIR_NAME}_$TIMESTAMP"
else
    echo "백업할 FE가 존재하지 않습니다"
fi

########################################
# [3] Git Clone 및 체크아웃
########################################
echo "[3] 이전 폴더 제거 및 Git Clone..."
cd "$FE_DIR"
rm -rf "$DIR_NAME"
git clone "$REPO_URL" "$DIR_NAME"
cd "$DIR_NAME"
git checkout "$BRANCH_NAME"
cd kakaobase

########################################
# [4] npm 실행
########################################
npm install
npm run build

########################################
# [5] PM2 프로세스 재시작
########################################
echo "[5] PM2 프로세스 중단 및 새 앱 실행..."
pm2 delete prod-fe || echo "⚠️ 기존 프로세스 없음"

pm2 start "npm run start -- -p $PORT" \
    --name prod-fe

pm2 save

########################################
# [6] 헬스체크 및 롤백
########################################
echo "[6] FE 헬스체크 중..."
sleep 5  # SSR 서버 부팅 대기

if curl -fsSL "$HEALTH_URL" | grep -qi "<!DOCTYPE html>"; then
    echo "헬스체크 통과 - 배포 성공"
else
    echo "헬스체크 실패 - 롤백 수행 중..."

    # 기존 프로세스 종료
    pm2 delete prod-fe

    # 가장 최근 백업 디렉토리 가져오기
    LAST_BACKUP=$(ls -td "$BACKUP_DIR"/"${DIR_NAME}"_* | head -n 1)
    if [ -d "$LAST_BACKUP" ]; then
        echo "⏪ 롤백: $LAST_BACKUP → $FE_DIR/$DIR_NAME"
        rm -rf "$FE_DIR/$DIR_NAME"
        cp -r "$LAST_BACKUP" "$FE_DIR/$DIR_NAME"
        cd "$FE_DIR/$DIR_NAME/kakaobase"

        npm install
        npm run build

        pm2 start "npm run start -- -p $PORT" --name prod-fe
        pm2 save

        echo "✅ 롤백 완료"
    else
        echo "롤백 실패: 백업 디렉토리를 찾을 수 없습니다"
        exit 1
    fi
fi

echo "✅ FE 배포 스크립트 완료"
```

`prod-ai-deploy.sh`

```bash
#!/bin/bash

set -e

########################################
#   환경변수
########################################

SECRETS_DIR=~/app-dev/secretes
ENV_FILE="$SECRETS_DIR/.env"
PERSONA_FILE="$SECRETS_DIR/persona.json"

########################################
# [0] 설정
########################################
APP_DIR="main-ai"
PORT=8000
BASE_DIR=~/app-prod/
REPO_URL="https://github.com/100-hours-a-week/22-tenten-ai.git"
BRANCH_NAME="main"
BACKUP_DIR="$BASE_DIR/backup"
VENV_DIR="$BASE_DIR"/"$APP_DIR"/venv
LOG_FILE="$BASE_DIR"/"$APP_DIR"/ai-log.log

########################################
# [1] 백업
########################################
echo "[1] 기존 앱 백업..."
mkdir -p "$BACKUP_DIR"
if [ -d "$BASE_DIR"/"$APP_DIR" ]; then
    TIMESTAMP=$(date +%Y%m%d-%H%M%S)
    cp -r "$BASE_DIR"/"$APP_DIR" "$BACKUP_DIR/app_$TIMESTAMP"
    echo "✅ 백업 완료: app_$TIMESTAMP"
else
    echo "⚠️ 백업 대상 없음"
fi

########################################
# [2] 앱 클론 및 빌드
########################################
echo "[2] 새 코드 클론..."
cd "$BASE_DIR"
rm -rf "$APP_DIR"
git clone "$REPO_URL" "$APP_DIR"
cd "$APP_DIR"
git checkout "$BRANCH_NAME"

cp "$ENV_FILE" .env
cp "$PERSONA_FILE" persona.json
########################################
# [3] venv 설정 및 의존성 설치
########################################

echo "[3] 가상환경 설정..."
python3 -m venv "$VENV_DIR"
source "$VENV_DIR/bin/activate"

pip install --upgrade pip
pip install -r requirements-gcp.txt

########################################
# [4] 기존 서버 종료
########################################
echo "[4] 기존 FastAPI 서버 종료..."
pkill -f "python main.py --mode gcp" || echo "⚠️ 실행 중인 서버 없음"

########################################
# [5] FastAPI 실행
########################################
echo "[5] FastAPI 서버 실행 중..."

nohup python main.py --mode gcp > "$LOG_FILE" 2>&1 &

sleep 15  # 모델 로딩 시간 확보

########################################
# [6] 헬스체크 및 롤백
########################################
echo "[4] 헬스체크 시작..."

success=false

for i in {1..25}; do
    if nc -z localhost "$PORT"; then
        echo "✅ 서버 포트 $PORT 열림 - 헬스체크 성공"
        success=true
        break
    fi
    echo "⏳ 서버 준비 중... (${i}/25)"
    sleep 5
done

if [ "$success" = true ]; then
    echo "🚀 FastAPI 배포 성공"
else
    echo "❌ 헬스체크 실패 - 롤백 시작"

    echo "🛑 FastAPI 프로세스 종료..."
    pkill -f "python main.py --mode gcp" || echo "⚠️ 실행 중인 서버 없음"
    sleep 3

    LAST_BACKUP=$(ls -td "$BACKUP_DIR"/app_* 2>/dev/null | head -n 1)
    if [ -d "$LAST_BACKUP" ]; then
        echo "⏪ 롤백: $LAST_BACKUP → $APP_PATH"
        rm -rf "$APP_PATH"
        cp -r "$LAST_BACKUP" "$APP_PATH"
        cd "$APP_PATH"

        echo "🔁 롤백 후 가상환경 재활성화 및 재실행..."
        source "$APP_PATH/venv/bin/activate"
        nohup python main.py --mode gcp > "$APP_PATH/ai-log.log" 2>&1 &
        echo "✅ 롤백 완료"
    else
        echo "❌ 롤백 실패: 백업 디렉토리 없음"
        exit 1
    fi
fi
```

**✅ 수작업 기반에서 Git 기반 스크립트 자동화 변경 이유**

 기존에는 로컬에서 Spring Boot와 Next.js 애플리케이션을 빌드한 뒤, `.jar`, `.next`, SQL 파일을 SFTP로 EC2 인스턴스에 전송하는 방식으로 배포를 계획했다. 그러나 이 방식은 파일 용량이 크기 때문에 전송에 시간이 오래 걸리고, 네트워크 상태나 사용자 실수에 따라 안정성이 떨어질 수 있다는 단점이 있었다.

 이를 보완하기 위해 실제 운영에서는 로컬에서 서버로 푸시하는 방식이 아닌, 서버에서 직접 Git 리포지토리를 클론하고 빌드 및 실행까지 처리하는 풀(Pull) 방식으로 배포 전략을 전환했다. 이 구조는 서버 내에서 통일된 빌드 환경을 유지할 수 있어, 개발자 로컬 환경 간 차이로 인해 생길 수 있는 실행 결과의 불일치를 방지할 수 있다.

 또한, 반복적인 수동 작업 과정에서 발생할 수 있는 실수를 줄이기 위해 배포 과정을 스크립트로 자동화하였다. 스크립트 실행만으로 Git 클론, 빌드, 실행까지 이어지며, 사용자 개입을 최소화하고 일관된 배포 흐름을 유지할 수 있게 되었다.

 애플리케이션 실행 방식도 기존의 `nohup` 기반에서 PM2 프로세스 매니저를 활용하는 방식으로 전환되었다. 이를 통해 실행 상태 확인, 재시작, 로그 기록 등 운영 관리가 훨씬 체계적으로 가능해졌다.

 마지막으로, 배포 이후 서비스의 정상 동작 여부를 사람이 직접 확인하던 방식에서 벗어나, curl 기반의 헬스체크나 포트 상태 확인을 스크립트 내에 포함시켜 자동으로 검증하고, 실패 시에는 즉시 롤백이 이루어지도록 구성하였다.

 결과적으로, 초기에는 단순하고 수동적인 방식으로 배포를 구성했지만, 실제 운영 환경에서는 속도, 안정성, 유지보수 효율성을 확보하기 위해 Git 기반의 코드 관리, 스크립트 자동화, PM2 기반 프로세스 관리, 그리고 백업 및 롤백 시스템을 포함한 구조로 전환하였다. 이 전략은 안정적인 반복 배포를 가능하게 했으며, 추후 CI/CD 자동화 환경으로 확장할 수 있는 기반을 마련하는 데에도 유리했다.

### 2.4  비용 계획 vs 실측 (작성 중)

**🔹 기존 계획**

| 항목 | 월간 비용 추정 (730시간 기준) |
| --- | --- |
| 프론트/백/DB (t3.medium, CPU 2, RAM 4GiB) | $37.96 ($0.052/h) |
| AI 서버 (n1-standard-2, CPU 2, RAM 8GiB+ T4(16GiB) 2개)  | $441 ($0.604/h) |
| **총합** | $478.96 |
| **-$300 크레딧** | **$178.96** |

**🔹 실측**

| 항목 | 월간 비용 |
| --- | --- |
| 프론트/백/DB (t3.medium, CPU 2, RAM 4GiB) | $ |
| AI 서버 (g2-standard-12, vCPU 12, 메모리 48GB + L4(16GiB) 2개)  | $ |
| **총합** | $ |
| **-$300 크레딧** | **$** |

**✅** 

### 2.5 구축 과정의 주요 문제 사항

 프로젝트를 실제로 구축하고 운영하면서 다음과 같은 **현실적 문제**들이 발생했고, 이는 추후 시스템 고도화 필요성을 느끼는 계기가 되었다.

**🔹 1. 수동 배포의 피로도와 신뢰성 저하**

- CI/CD를 도입하지 않았기 때문에, **클라우드 담당자가 직접 SSH로 접속하여 스크립트를 수정하고 실행**해야 했다.
- 특히 팀원 간 작업 시간이 달라, **야간 작업자가 배포 후 오류 발생 여부를 직접 눈으로 확인하고 반복적으로 확인**해야 했다.
    
    → 실제로 클라우드 팀원이 새벽에 30분 간격으로 수면을 반복하며 상태를 점검하였다.
    

**🔹 2. 환경 차이에 의한 배포 실패**

- Docker를 도입하지 않았기 때문에, **개발 환경과 운영 환경 간 설정 불일치**로 인한 문제가 발생했다.
- 특히 프론트엔드 초기에는 Next.js `.env` 설정이 빌드와 다르게 적용되어, **운영 환경에서 오류가 발생한 전례**가 있다.
- FastAPI의 경우도 Python 의존성 및 캐시 문제로 인해, 새로 clone한 코드가 .gitignore에 포함된 env 설정에 따라 의도치 않게 실패하거나 실행 지연**되는 현상이 있었다.

**🔹 3. 배포 중 서비스 중단 가능성**

- `nohup` 기반 실행으로 인해 **실행 중인 프로세스를 추적하거나 재시작, 롤백**이 어렵고,
    
    PM2 도입 전에는 로그 확인이나 상태 점검도 일일이 `ps`, `tail`, `kill` 명령으로 수동 처리해야 했다.
    
- FastAPI의 경우 모델 로딩 시간이 길어, `sleep`이 충분하지 않으면 **헬스체크 실패로 이어지고, 롤백도 명확히 설계되어 있지 않아** 장애 대응에 시간이 소요되었다.

## 3. 결론 및 향후 방향

### 3.1 요약

 초기 설계는 최소 구성과 수동 배포 전략을 통해 빠른 MVP 구현을 목표로 하였다. 이 전략은 초기에는 효과적이었으나, 실제 사용자 증가 및 반복 배포 상황에서 다음과 같은 **한계점**이 명확히 드러났다:

- **운영 안정성 저하**: 수동 배포 과정에서의 오류 가능성과 운영자 피로도가 누적되었으며, 스크립트 변경에 따른 배포 실패 사례도 발생했다.
- **환경 불일치 문제**: Docker 미도입으로 인해 개발/운영 환경 간 의존성 불일치로 인한 실행 오류가 반복되었다.
- **배포 신뢰도 부족**: 로컬 빌드 후 서버에 업로드하는 구조는 일관된 실행 환경을 보장하지 못했으며, rollback 체계도 부실했다.
- **비효율적 자원 운영**: FastAPI는 실행 시간 편차가 크고, health check 미비로 장애 대응이 어려웠다.

이러한 문제들을 해결하기 위해, 프로젝트 후반부에는 다음과 같은 **구조적 개선**이 적용되었다:

- Git 기반 코드 배포 및 서버 내 빌드 수행으로 실행 환경 일관성 확보
- PM2 도입을 통한 서비스 실행, 모니터링, 재시작 자동화
- `curl` 및 `netcat`을 활용한 배포 후 health check 도입 및 rollback 자동화
- 배포 전 백업 및 디렉토리 관리 표준화 (`be/`, `fe/`, `backup/` 등)
- FastAPI 서버 모델 로딩 시간에 맞춘 dynamic health check 구성

이러한 개선은 단순한 배포 절차 최적화를 넘어, **서비스 연속성 보장, 운영 효율성 향상, 오류 대응 시간 단축** 등의 실질적인 성과를 도출하였다.

### 3.2 향후 개선 사항

지속적인 서비스 안정성과 배포 신뢰성 강화를 위해, 다음과 같은 **전략적 개선을 고려하고자 한다.**

| 구분 | 개선 항목 | 상세 설명 |
| --- | --- | --- |
| **배포 자동화** | CI/CD 파이프라인 도입 | GitHub Actions 기반 자동 배포 구성 → PR 머지 시 `dev`, `prod` 브랜치에 따라 배포 자동화 →  Discord 연동으로 배포 시작/성공/실패 알림 |
| **인프라 컨테이너화** | Docker 기반 통합 환경 구성 | 서비스별 Dockerfile 정의 및 `.env` 구성 표준화 → 개발/운영 환경 간 일관성 확보 → Docker Compose → 이후 ECS/EKS, Cloud Run 확장 고려 |
| **배포 신뢰성 향상** | Blue-Green 전략 전환 | 현재 단일 인스턴스 배포에서 벗어나 무중단 배포 구조 도입 → ALB, Cloud Run revision 기반 롤백 |
| **모니터링** | CloudWatch, Grafana 도입 | PM2 로그 외에 중앙 수집 기반 log/metric 통합 → 이상 탐지, 성능 분석 가능 |
| **보안 강화** | 환경변수 관리 및 IAM 정책 정비 | `.env`를 `.gitignore` 적용 및 AWS Parameter Store 또는 Secrets Manager로 분리 → EC2 → Bastion Host 접속 제한 설정 → SSL 인증서 갱신 자동화(Certbot renew) |
| **비용 최적화** | 인스턴스 유형 정리 및 예약 인스턴스 활용 | EC2 및 GCE 인스턴스의 유형 및 사용량 분석 후 → 적절한 스케일 다운 및 예약 인스턴스 활용 고려 |