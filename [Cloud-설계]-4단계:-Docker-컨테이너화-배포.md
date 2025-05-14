## 1. Docker 개요

Docker는 "컨테이너 기반의 가상화 기술"로, 애플리케이션을 그에 필요한 환경과 함께 패키징하여 어디서나 일관되게 실행할 수 있도록 해주는 도구다.

컨테이너는 OS 수준에서 격리된 환경을 제공하며, VM 대비 가볍고 빠르다.
도커는 이러한 컨테이너를 만들고 관리하기 위한 대표적인 플랫폼이다.

## 2.  Docker를 도입해야 하는 이유

(1) 의존성 표준화 및 패키지 일관성 유지

| **`AS-IS`** | 인스턴스에 직접 Node.js, JDK 등 수동 설치 → 버전 충돌 위험 있음 |
| --- | --- |
| **`TO-BE`** | Dockerfile로 각 서비스의 런타임과 패키지 버전을 고정 → 재현성 + 일관성 확보 |

(2) 실행 간소화 및 확장, 관리 편의성

| **`AS-IS`** | 단일 인스턴스에서 CI/CD로 배포는 자동화했지만, 서비스가 밀집되어 있어 관리와 확장에 제약 있음 |
| --- | --- |
| **`TO-BE`**  | Docker로 서비스 분리 + 서브넷 분리 운영 → 로그/모니터링은 Grafana, 상태 관리는 컨테이너 단위로 간결화 |

(3) CI/CD 자동화 파이프라인 향상

| **`AS-IS`** | GitHub Actions 기반 배포 자동화 중이지만, 쉘 스크립트 수동 실행 |
| --- | --- |
| **`TO-BE`** | GitHub Actions → Docker 빌드 → ECR 푸시 → CodeDeploy로 무중단 Blue/Green 배포 완성도 ↑ |

(4) 멀티 클라우드 대응

| **`AS-IS`** | AWS에서 모든 서비스 밀집 → GCP의 AI 서비스와 통합은 퍼블릭 통신 기반으로 구성 |
| --- | --- |
| **`TO-BE`** | 서비스 간 공통 컨테이너 이미지 활용으로 클라우드 분산 구조를 쉽게 유지 가능, 퍼블릭/사설 통신 구조 모두 대응 가능 |

### 2-1. 추가 서비스 도입 이유

(1) Grafana

| **`AS-IS`** | `top`, `tail`, `ps` 등 수동 명령어로 서버 상태 모니터링. |
| --- | --- |
| **`TO-BE`** | Grafana를 통해 실시간 시각화, 알림 설정 가능. 운영 안정성 향상. |

(2) Bastion Host

| **`AS-IS`** | 모든 인스턴스에 직접 퍼블릭 접근 설정. 보안 그룹 관리 어려움. |
| --- | --- |
| **`TO-BE`** | Bastion 서버 한 대만 퍼블릭 오픈, 나머지 서버는 Private Subnet에 위치. SSH 접근 단일화 및 보안 강화. |

(3) CloudWatch

| **`AS-IS`** | EC2 접속 후 로그 직접 확인, 배포/오류 감지 지연. |
| --- | --- |
| **`TO-BE`** | CloudWatch를 통해 로그 및 지표 자동 수집, 알림 설정으로 운영 효율성 개선. |

(5)Redis

(6)Peering

## 3. 최종 아키텍처 기반 도입 구조

- 컨테이너 구조 다이어그램

```
[프론트엔드]  nextjs:14.1.4
[백엔드]      springboot:3.4.4
[AI서비스]    fastapi:latest (GCP GCE)
[DB]          mysql:8.0 (AWS EC2 내부 컨테이너 or 별도 설치)
```
![docker0422-4단계 drawio](https://github.com/user-attachments/assets/e078f1b5-e124-458a-8feb-b76e676afc39)



- 프론트, 백 컴포넌트는 AWS 내 Blue/Green 배포를 위해 Auto Scaling Group으로 구성됨
- GCP에서는 GCE 인스턴스에 AI 서비스 컨테이너 단독 실행
- Peering과 Bastion으로 GCP , AWS SSH 접속 가능
- GitHub Actions → ECR Push → CodeDeploy → ASG 배포의 흐름을 통해 무중단 배포 자동화 가능

---

## 4. 기술 구성 명세

### Docker 이미지 및 포트 구성

| 서비스 | 환경 | 컨테이너&ASG 이름 | 이미지 이름 | ENV 설정 | 포트 | 컨테이너 수 |
| --- | --- | --- | --- | --- | --- | --- |
| Next.js | dev | `next-blue`,
`next-green` | nextjs:14.1.4 | NODE_ENV=development | 3000 | 1~2 |
|  | prod | `next-blue`,
`next-green` |  | NODE_ENV=production | 3000 | 1~2 |
| Spring | dev | `next-blue`,
`next-green` | springboot:3.4.4 | SPRING_PROFILES_ACTIVE=dev | 8080 | 1~2 |
|  | prod | `spring-blue`,
`spring-green` |  | SPRING_PROFILES_ACTIVE=prod | 8080 | 1~2 |
| FastAPI | prod | `fastapi-prod` | fastapi:latest | MODEL_PATH=/models | 5000 | 1 |
| MySQL | dev |  | mysql:8.0 | MYSQL_ROOT_PASSWORD=rootMYSQL_DATABASE=mydb | 3306 |  |
|  | prod |  |  | 운영 EC2에 직접 설정  | 3306 |  |
| Redis | dev |  |  | 운영 EC2에 직접 설정(캐시서버) | 6379 |  |
|  | prod |  |  |  | 6379 |  |
| Host OS |  |  | Ubuntu 22.04 LTS |  |  |  |

### Dockerfile

**Next.js**

- `Dockerfile.dev`

```
FROM node:18

WORKDIR /app
COPY . .
RUN npm install && npm run build

CMD ["npm", "run", "start"]
```

- `Dockerfile` (prod)

```
FROM node:18 as builder
WORKDIR /app
COPY . .
RUN npm install && npm run build
```

**Spring Boot**

- `Dockerfile.dev`

```
FROM openjdk:17-jdk
WORKDIR /app
COPY . .
RUN ./gradlew build --no-daemon
CMD ["java", "-jar", "build/libs/app.jar"]
```

- `Dockerfile` (prod)

```
FROM openjdk:17-jdk
COPY build/libs/app.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**FastAPI**

- `Dockerfile` (prod)

```
FROM python:3.10
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "5000"]
```

### workflows

- Next.js

```yaml
name: Deploy Frontend (Next.js)

on:
  push:
    branches:
      - release
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          region: ap-northeast-2

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1

      - name: Build and push Docker image to ECR
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry
          ECR_REPOSITORY: frontend
        run: |
          DATE_TAG=$(date +'%Y%m%d-%H%M')
          BRANCH_NAME=$(echo "${GITHUB_REF}" | sed 's|refs/heads/||')
          docker build -f ./frontend/Dockerfile.$BRANCH_NAME -t $ECR_REGISTRY/$ECR_REPOSITORY:$BRANCH_NAME-$DATE_TAG -t $ECR_REGISTRY/$ECR_REPOSITORY:latest ./frontend
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$BRANCH_NAME-$DATE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest

      - name: Deploy to AWS EC2 (only if main)
        if: github.ref == 'refs/heads/main'
        uses: appleboy/ssh-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            DATE_TAG=$(date +'%Y%m%d')
            docker stop frontend || true
            docker rm frontend || true
            docker pull ${{ steps.login-ecr.outputs.registry }}/frontend:prod-$DATE_TAG
            docker run -d --name frontend -p 3000:3000 ${{ steps.login-ecr.outputs.registry }}/frontend:prod-$DATE_TAG
```
```

- Spring deploy.yml

```yaml
name: Deploy Backend (Spring)

on:
  push:
    branches:
      - release/**
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          region: ap-northeast-2

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1

      - name: Build and push Docker image to ECR
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          ECR_REPOSITORY: backend
        run: |
          DATE_TAG=$(date +'%Y%m%d-%H%M')
          BRANCH_NAME=$(echo "${GITHUB_REF}" | sed 's|refs/heads/||')
          docker build -f ./backend/Dockerfile.$BRANCH_NAME -t $ECR_REGISTRY/$ECR_REPOSITORY:$BRANCH_NAME-$DATE_TAG -t $ECR_REGISTRY/$ECR_REPOSITORY:latest ./backend
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$BRANCH_NAME-$DATE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest

      - name: Deploy to AWS EC2 (only if main)
        if: github.ref == 'refs/heads/main'
        uses: appleboy/ssh-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            DATE_TAG=$(date +'%Y%m%d')
            docker stop backend || true
            docker rm backend || true
            docker pull ${{ steps.login-ecr.outputs.registry }}/backend:prod-$DATE_TAG
            docker run -d --name backend -p 8080:8080 ${{ steps.login-ecr.outputs.registry }}/backend:prod-$DATE_TAG
```

```

- FastAPI

```yaml
name: Deploy AI (FastAPI)

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v3

      - name: Login to Docker Hub
        run: echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin

      - name: Build and Push Docker Image
        env:
          DOCKER_REPO: ${{ secrets.DOCKER_USERNAME }}/ai
        run: |
          DATE_TAG=$(date +%Y%m%d-%H%M')
          docker build -f ./ai/Dockerfile.prod -t $DOCKER_REPO:prod-$DATE_TAG -t $DOCKER_REPO:latest ./ai
          docker push $DOCKER_REPO:prod-$DATE_TAG
          docker push $DOCKER_REPO:latest

      - name: Deploy to GCP GCE
        uses: appleboy/ssh-action@v0.1.7
        with:
          host: ${{ secrets.GCP_GCE_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_PRIVATE_KEY }}
          script: |
            DATE_TAG=$(date +'%Y%m%d')
            docker stop ai || true
            docker rm ai || true
            docker pull ${{ secrets.DOCKER_USERNAME }}/ai:prod-$DATE_TAG
            docker run -d --name ai -p 5000:5000 ${{ secrets.DOCKER_USERNAME }}/ai:prod-$DATE_TAG
```

- 롤백 deploy-version.yml

```yaml
name: Rollback Version

on:
  workflow_dispatch:
    inputs:
      service:
        description: 'Service name (backend, frontend, ai)'
        required: true
      image_tag:
        description: 'Docker image tag (e.g. prod-20250424)'
        required: true

jobs:
  rollback-version:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy specific tag
        uses: appleboy/ssh-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            SERVICE=${{ github.event.inputs.service }}
            IMAGE_TAG=${{ github.event.inputs.image_tag }}
            if [ "$SERVICE" = "ai" ]; then
              docker stop ai || true
              docker rm ai || true
              docker pull ${{ secrets.DOCKER_USERNAME }}/ai:$IMAGE_TAG
              docker run -d --name ai -p 5000:5000 ${{ secrets.DOCKER_USERNAME }}/ai:$IMAGE_TAG
            else
              docker stop $SERVICE || true
              docker rm $SERVICE || true
              docker pull ${{ secrets.ECR_REGISTRY }}/$SERVICE:$IMAGE_TAG
              if [ "$SERVICE" = "frontend" ]; then
                docker run -d --name $SERVICE -p 3000:3000 ${{ secrets.ECR_REGISTRY }}/$SERVICE:$IMAGE_TAG
              else
                docker run -d --name $SERVICE -p 8080:8080 ${{ secrets.ECR_REGISTRY }}/$SERVICE:$IMAGE_TAG
              fi
```

---

### 이미지 관리 정책

| 항목 | 전략 |
| --- | --- |
| **이미지 빌드** | GitHub Actions에서 소스 변경 시 Dockerfile 기반으로 자동 빌드 |
| **저장소** | AWS ECR에 서비스별로 분리하여 저장 (`backend:latest`, `frontend:release-0424` 등) |
| **태깅 전략** | `prod-YYYYMMDD`, `release-YYYYMMDD-HHMM`, `latest` 기준으로 명확히 관리 |
| **보안** | IAM Role + ECR 정책으로 접근 제어 |

### 환경 별 컨테이너 설정 차이

| 환경 | 특징 |
| --- | --- |
| **개발(dev)** | - ECR에 `release` 태그 이미지 사용- 환경 변수로 `NODE_ENV=development`, `SPRING_PROFILES_ACTIVE=dev` 등 주입- 빌드된 컨테이너를 단일 인스턴스에서 테스트 실행 |
| **운영(prod)** | - `prod` 브랜치 Push → `prod` 이미지 빌드- Blue/Green ASG로 배포- `NODE_ENV=production`, `SPRING_PROFILES_ACTIVE=prod` 사용- CloudWatch + GitHub Actions 기반 CI/CD 연동
-Grafana, Cloud Logging 모니터링 |

---

## 5.  기대 효과 (예상 정량적 근거 포함)

| 항목 | 기존 방식 | Docker 도입 후 |
| --- | --- | --- |
| 환경 설정 시간 | 1명당 평균 30분 | 2~3분 (이미지 pull 후 바로 실행) |
| 배포 에러율 | 10% 이상 (환경 차이 등) | 거의 0% (모든 환경 동일 이미지) |
| 배포 속도 | 약 15분 (수동 설치 포함) | 약 1~2분 (이미지 기반 deploy) |
| 다중 환경 통합도 | 낮음 (AWS/GCP 별도 구성) | Docker로 공통화 가능 |
| 무중단 배포 유무 | 불가능 (다운 타임 발생) | Blue/Green + TG 전환 가능 |

---

## 결론

우리가 구축한 클라우드 기반 인프라에서 Docker는 **환경 재현성, 배포 속도, 운영 유연성** 모두를 확보할 수 있는 것이 핵심.

우리는 이미 GitHub Actions 기반 CI, Docker 이미지 빌드 및 ECR 저장소 활용,

그리고 CodeDeploy→ALB를 통한 Blue/Green 무중단 배포까지 자동화한 상태.

이 구조는 추후 ArgoCD, Helm 등으로의 확장도 수월.