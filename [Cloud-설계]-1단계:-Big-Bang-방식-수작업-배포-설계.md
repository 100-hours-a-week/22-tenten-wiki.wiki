
클라우드 설계 문서 목차

<a href="https://github.com/100-hours-a-week/22-tenten-wiki/wiki/%5BCloud-%EC%84%A4%EA%B3%84%5D-1%EB%8B%A8%EA%B3%84:-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84">1단계: Big Bang 방식 수작업 배포 설계</a>

<a href="https://github.com/100-hours-a-week/22-tenten-wiki/wiki/%5BCloud-%EC%84%A4%EA%B3%84%5D-2%EB%8B%A8%EA%B3%84:-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84">2단계: CI(지속적 통합) 파이프라인 구축 설계</a>

<a href="https://github.com/100-hours-a-week/22-tenten-wiki/wiki/%5BCloud-%EC%84%A4%EA%B3%84%5D-3%EB%8B%A8%EA%B3%84:-CD(%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84">3단계: CD(지속적 배포) 파이프라인 구축 설계</a>

<a href="https://github.com/100-hours-a-week/22-tenten-wiki/wiki/%5BCloud-%EC%84%A4%EA%B3%84%5D-4%EB%8B%A8%EA%B3%84:-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC">4단계: Docker 컨테이너화 배포</a>

<a href="https://github.com/100-hours-a-week/22-tenten-wiki/wiki/%5BCloud-%EC%84%A4%EA%B3%84%5D-5%EB%8B%A8%EA%B3%84:-Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98">5단계: Kubeadm 오케스트레이션</a>

<a href="https://github.com/100-hours-a-week/22-tenten-wiki/wiki/%5BCloud-%EC%84%A4%EA%B3%84%5D-6%EB%8B%A8%EA%B3%84:-Kubernetes(AWS-ECS-or-EKS)%EA%B8%B0%EB%B0%98-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94">6단계: Kubernetes(AWS EKS)기반 배포 자동화</a>

---

 현재 본 프로젝트에서는 카카오테크 부트캠프 수강생 전용 커뮤니티 ‘KakaoBase’ 를 개발중이다. 수강생들에게 서비스를 배포하기 위해 필요한 자원들을 클라우드로 구축할 예정이다. 본 프로젝트에서 클라우드를 사용하는 이유는 다음과 같다.

- 팀 내에서 사용할 수 있는 하드웨어 부재
- 자원을 On-demand 로 필요한 만큼만 사용 가능

현 프로젝트는 빅뱅 배포를 통해 새로운 애플리케이션을 인스턴스에 모든 기능, 컴포넌트, 설정 등을 한 번에 올려, 단순하고 빠른 서비스를 목표로 했다.

---

## 1. 빅뱅 배포 방식

### 빅뱅 배포 방식 선택 이유

- 초기 사용자는 소수이며, 단순하고 쉬운 방법으로 배포 가능
- 예산 내에서 클라우드 사용 예정으로, 비용을 고려해 EC2 1대에서 Next.js + Spring + DB를 통합 운영하고, GPU가 필요한 AI만 GCP에서 분리 구성
- 초기에는 `dev`와 `prod` 포트를 분리하여 기능 개발과 운영 코드를 명확히 구분하였으며, 최대한 유연한 배포를 위해 EC2 내 실행 시, 병렬 테스트가 가능하도록 구성함.
- 로컬에서 `.jar`, `Next.js 빌드 결과`, `DB dump.sql` 등을 SFTP를 통해 EC2 인스턴스에 수동 전송하여 실행함.

### 1-1. 배포 플랫폼 선정 과정

월간 비용 비교 

1. 모든 구성 AWS 사용 시

| 항목 | 월간 비용 추정  |
| --- | --- |
| 프론트/백/DB<br>t3.medium<br>(CPU 2, RAM 4GiB) | $37.96 <br>($0.052/h) |
| AI 서버 <br>g4dn.2xlarge<br>(GPU 1, CPU 8, RAM 32GiB) | $675.25<br>($0.925/h) |
| **총합** | $713.21 |
1. 모든 구성 GCP 사용시

| 항목 | 월간 비용 추정  |
| --- | --- |
| 프론트/백/DB <br>e2-standard-2<br>(CPU 2, RAM 8GiB) | $64.05 <br>($0.088/h) |
| AI 서버 <br>n1-standard-2 <br>(CPU 2, RAM 8GiB)<br>+ T4(16GiB) 2개  | $441 <br>($0.604/h) |
| **총합** | **₩505.05** |
| **-$300 크레딧** | **$205.05** |
1. AI 서버만 GCP로 분리 시

| 항목 | 월간 비용 추정 (730시간 기준) |
| --- | --- |
| 프론트/백/DB <br>t3.medium<br>(CPU 2, RAM 4GiB) | $37.96 ($0.052/h) |
| AI 서버 <br>n1-standard-2 <br>(CPU 2, RAM 8GiB)<br>+ T4(16GiB) 2개  | $441 ($0.604/h) |
| **총합** | $478.96 |
| **-$300 크레딧** | **$178.96** |


결론

AWS + GCP 사용시

- 모든 구성 AWS 사용 대비 $534.25 **절감**
- GCP 사용 대비 $26.09 **절감**
- $300 크레딧이 나오므로 AWS + GCP 활용과 적절한 시간 배분이 가장 효율적

---

## 2. 인프라 구성도

```
nginx
/etc/nginx/sites-available/default 

[AWS EC2]
  ├── Nginx (80) 리버스 프록
  │   ├── /               → Next.js (prod)      → localhost:3000
  │   ├── /dev            → Next.js (dev)       → localhost:3001
  │   ├── /api            → Spring Boot (prod)  → localhost:8080
  │   ├── /dev-api        → Spring Boot (dev)   → localhost:8081
  │   └── /ai             → FastAPI             → http://<GCE-IP>:5000
  └─── MySQL
     ├── myapp_prod (DB for prod)
     └── myapp_dev  (DB for dev)
  
  [GCP GCE (GPU)]
  ├── FastAPI
```
![docker0422-1단계 drawio](https://github.com/user-attachments/assets/41e1ebab-e39b-4331-bfb6-f6ca5813b077)




### 2-1. 배포 절차 및 역할

- 배포 전 해야할 것
    - EC2, GCE 인스턴스 생성 및 외부 IP 설정 확인
    - 포트: EC2 80/22/443 열기, GCE 5000 방화벽 허용
    - FastAPI 서버 URL을 Spring에서 접근 가능하도록 환경변수 설정
    - DB 등 외부 의존 서비스 사전 연결 확인
    - dev, prod 프레임워크에서 분리하기
    - dev, prod 프레임 워크에서 분리하기
    
### BE(Spring) application.yml 설정
    
    ### `application.yml`
    
```yaml
spring:
  profiles:
    active: dev  # 기본 실행 환경

---
spring:
  profiles: dev
  datasource:
    url: jdbc:mysql://localhost:3306/myapp_dev
    username: root
    password: devpass
  server:
    port: 8081

  ai:
    url: http://localhost:5000/ai  # 로컬 FastAPI 엔드포인트

---
spring:
  profiles: prod
  datasource:
    url: jdbc:mysql://localhost:3306/myapp_prod
    username: root
    password: prodpass
  server:
    port: 8080

  ai:
    url: http://<FASTAPI-IP>:5000/ai  # FastAPI GCP GCE IP 또는 내부 VPN 주소

```
    
### 실행 방법
    
    ```bash
    
    # dev
    java -jar -Dspring.profiles.active=dev app.jar
    
    # prod
    java -jar -Dspring.profiles.active=prod app.jar
    ```
    
    ---
    
### 2. FE(**Next.js) 환경 설정**
    
    ### `.env.local`, `.env.production`
    
    ```
    dotenv
    
    # .env.local (개발 환경)
    NEXT_PUBLIC_API_URL=http://localhost:8081/dev-api

    
    # .env.production (운영 환경)
    NEXT_PUBLIC_API_URL=https://yourdomain.com/api

    ```
    
    | NEXT_PUBLIC_으로 시작하면 클라이언트에서도 사용 가능
     
    
### 실행 방법
    
    ```bash
    # dev
    npm run dev  # 자동으로 .env.local 사용
    
    # prod
    npm run build
    serve -s build -l 3000  # 자동으로 .env.production 사용
    ```
    
    > process.env.NEXT_PUBLIC_API_URL 이렇게 코딩에 쓰면 자동 적용됨
    > 
    
    ---
    
### 3. AI(**FastAPI) 환경 설정**
    
    ### `config.py`
    
    ```python
    import os
    
    class Settings:
        ENV = os.getenv("ENV", "dev")
    
        if ENV == "prod":
            DB_URL = "mysql://root:prodpass@localhost:3306/myapp_prod"
            MODEL_PATH = "/models/prod_model.pt"
        else:
            DB_URL = "mysql://root:devpass@localhost:3306/myapp_dev"
            MODEL_PATH = "/models/dev_model.pt"
    
    settings = Settings()
    ```
    
    ### `.env`
    
    ```
    dotenv
    
    ENV=dev     # 또는 prod
    ```
    
### 실행 방법
    
    ```bash

    
    # prod
    ENV=prod uvicorn app:app --host 0.0.0.0 --port 5000
    ```
    
   | 또는 python-dotenv 설치 시 자동 로딩도 가능
    


### 2-2. 배포 절차

| hazel.kim(김희재)  | 백엔드 담당/ AI 담당 |
| --- | --- |
| marcello.lee(이정민) | 프론트 담당/ AI 담당 |


- Dev 배포 체크리스트
- [ ]  EC2/GCE 접속 전 상태 확인
    
    `ssh ubuntu@<dev-EC2-IP>` / `ssh ubuntu@<dev-GCE-IP>`
    
- [ ]  로컬에서 Spring, Next.js 빌드
- [ ]  빌드 결과 및 SQL 파일 서버 전송 (`sftp` 사용)
- [ ]  EC2에서 DB 복원
- [ ]  EC2에서 Spring 실행 (dev 기준)
- [ ]  EC2에서 Next.js 실행 (3001 포트)
- [ ]  GCP GCE 접속 후 FastAPI 실행
- [ ]  Nginx 설정 확인 및 재시작    
- [ ]  전체 서비스 정상 작동 확인 (Dev)
    - `http://<dev-EC2-IP>/`
    - `http://<dev-EC2-IP>/api`
    - `tail -f spring.log`


- Prod 배포 체크리스트

- [ ]  EC2/GCE 접속 전 상태 확인
    
    `ssh ubuntu@<prod-EC2-IP>` / `ssh ubuntu@<prod-GCE-IP>`
    
- [ ]  로컬에서 Spring, Next.js 빌드
- [ ]  빌드 결과 및 SQL 파일 서버 전송
- [ ]  운영 DB 백업 후 복원
- [ ]  EC2에서 Spring 실행 (prod 기준)
- [ ]  EC2에서 Next.js 실행 or Nginx 정적 서빙
- [ ]  GCP GCE 접속 후 FastAPI 실행
- [ ]  Nginx 설정 확인 및 HTTPS 적용 후 재시작
- [ ]  전체 서비스 정상 작동 확인 (Prod)
    - `https://<your-domain>/`
    - `https://<your-domain>/api`
    - `https://<your-domain>/ai`
    - `curl`, `Postman` 테스트
    - `tail -f spring.log`

### 2-2. 상세 스크립트


    ```bash
    ##deploy.sh !bin/bash 에 작성 후 bash deploy.sh로 스크립트 배포 가능
    
    ---
    
    ### 1.  **GCP 인스턴스 생성**
    
    1. https://console.cloud.google.com/ 에서 Compute Engine → VM 인스턴스 → 만들기
    2. 리전: `asia-northeast3` (서울)
    3. 머신 타입: ex) `e2-standard-2` 또는 `e2-micro`(무료티어, 성능 낮음)
    4. OS: Ubuntu 22.04 LTS
    5. 방화벽: HTTP, HTTPS 체크
    6. 완료 후 **SSH 접속**
    
    ---
    
    ### 1-1.  EC2 인스턴스 생성 절차 (AWS 콘솔 기준)
    
    1. **EC2 → 인스턴스 시작**
    2. OS: **Ubuntu 22.04 LTS**
    3. 인스턴스 유형: ex) `t2.micro` (프리티어)
    4. 키 페어 생성 or 선택
    5. 네트워크 설정:
        - 퍼블릭 서브넷
        - 자동 퍼블릭 IP: **활성화**
        - 보안 그룹 설정:
            - TCP 22 (SSH) - 내 IP
            - TCP 80 (HTTP) - Anywhere
            - TCP 443 (HTTPS) - Anywhere
    6. **인스턴스 시작 후 SSH 접속**
    
    ---
    
    ### 2.  **서버 준비 (공통 환경)**
    sftp ubuntu@<서버IP>
    # 내부 명령어
    put myapp.jar
    put -r build/
    put ai_server.py
    
    sudo apt update && sudo apt upgrade -y
    sudo apt install -y git nginx openjdk-17-jdk nodejs npm python3 python3-pip mysql-server  # 🔧 주석 제거하고 설치 포함
    
    ###3. Spring Boot 배포
    sudo apt install openjdk-17-jdk -y
    java -version  # 확인
    build.gradle 또는 pom.xml 프로젝트에서 ./gradlew bootJar
    
    JAR 복사 후:
    
    java -jar myapp.jar &
    #  백그라운드 실행 추가 (& 없으면 터미널 고정됨)
    #prod일 시 nohup java -jar -Dspring.profiles.active=prod build/libs/*.jar > spring.log 2>&1 &
    
    ###3-1. MySQL DB 덤프 가져와서 복원
    sftp ubuntu@<서버IP>
    sftp> put dump.sql
    
    ssh ubuntu@<서버IP>
    mysql -u root -p mydb < dump.sql
    # mydb는 dump.sql 안에 CREATE DATABASE 문이 없다면 미리 만들어야 함
    # 예:
    # mysql -u root -p
    # CREATE DATABASE mydb;
    
    ###4. React 프론트 배포
    sudo apt install -y nodejs npm
    npm install -g serve
    cd react-project
    npm install   # 🔧 꼭 빌드 전 설치
    npm run build
    serve -s build -l 3000 &
    프론트를 Nginx로 reverse proxy 해도 OK (권장)
    
    ### 5. AI 서비스 배포 (Python / FastAPI)
    sudo apt install python3 python3-pip -y
    pip install fastapi uvicorn torch transformers
    
    # ai_server.py 예시
    from fastapi import FastAPI
    from pydantic import BaseModel
    
    app = FastAPI()
    
    class PromptRequest(BaseModel):
        prompt: str
    
    @app.post("/ai")
    async def infer(data: PromptRequest):
        prompt = data.prompt
        return {"response": f"답변 예시 (입력: {prompt})"}
    
    uvicorn ai_server:app --host 0.0.0.0 --port 5000 & # > fastapi.log 2>&1 &
    # 백그라운드 실행 (&) 추가
    
    ### > fastapi.log 2>&1 & -> prod 배포 시 표준 에러와 표준 출력을 fastapi.log에 저장 
    
    ### 6. 리버스 프록시 구성
    Nginx 설치:
    
    sudo apt install nginx -y
    /etc/nginx/sites-available/default 수정 예시:
    
    #nginx
    server {
        listen 80;
    
        location / {
            root /home/ubuntu/build;  # 🔧 수정: serve 말고 Nginx로 서빙 시 사용
            index index.html;
            try_files $uri /index.html;
        }
    
        location /api {
            proxy_pass http://localhost:8080;
        }
    
        location /ai {
            proxy_pass http://GCP_AI_IP:5000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
    
    ### bash
    sudo systemctl restart nginx
    ```
---

## 3. 수작업 빅뱅 배포의 한계 및 개선 방안

| 구분 | 현재 상황 | 확장 시 문제 | 개선 방안 |
| --- | --- | --- | --- |
| **사용자 수** | 내부 테스트(부하테스트) or    소규모 사용자 대상 MVP | 서비스 확장에 따른 사용자 수 소폭 증가에도 트래픽 병목 가능성 있음. 재배포 번거로움 | Auto Scaling 활용 및 인프라 리소스 확장 설계 |
| 협업 문제 | FE, BE, AI 각 파트 내에서 개발 시 코드 충돌 발생 가능성 있지만 초기 단계라 업데이트 항목 적음 | 확장 시 매번 충돌 해결 번거로움 | CI/CD 자동화 및 모놀리식 구조에서 분산 아키텍처 전환 |
| **배포 실수 리스크** | 주 1~2회 배포이므로 실수 가능성 적음 및 수동 롤백 가 | 배포 주기 짧아질 시 인프라 인원 사이 배포 실수 가능성 있음 | GitHub Actions 기반 자동화된 빌드/배포 파이프라인 구성 |
| **로그/모니터링** | `tail -f`, `top`, `ps` 등으로 수동 확인 | 운영 안정성을 위한 통합 모니터링 점점 번거로워짐 | CloudWatch 및 Stackdriver 연동을 통한 통합 로그 수집 및 시각화 |
| 다운 타임 | 단순한 구조로 빠른 재시작 가능 | 다운타임 시 무중단 배포가 불가능하여 추후 사용자 불편 사항 발생 및 번거로움 | 무중단 배포 및 롤백이 가능한 Blue-Green 또는 Canary 배포 도입 |


### 3-1. 다운 타임 대책

1.  **Nginx를 활용한 다운타임 페이지 설정**
    - Nginx는 백엔드 서버가 죽었을 때 자동으로 `fallback.html` 또는 `공지.html`을 띄우도록 설정 가능
    - 예시 설정

```
#nginx

location / {
  proxy_pass http://localhost:8080;
  error_page 502 503 504 =200 /fallback.html;
  root /var/www/html;
}

```

- 페이지에 상세한 점검 시간(ex. 13:00 ~ 13:30/ 트래픽 적은 시간에 실행할 계획) 안내하기
```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>서비스 점검 중</title>
  <style>
    body {
      background: linear-gradient(135deg, #f9f9f9, #ececec);
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      color: #333;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }
    .container {
      text-align: center;
      padding: 2rem 3rem;
      background: white;
      border-radius: 12px;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.1);
    }
    h1 {
      font-size: 2rem;
      margin-bottom: 0.5rem;
      color: #e74c3c;
    }
    p {
      font-size: 1rem;
      margin-bottom: 1rem;
    }
    .time {
      font-weight: bold;
      color: #555;
    }
    .logo {
      width: 100px;
      margin-bottom: 1rem;
    }
  </style>
</head>
<body>
  <div class="container">
    <img src="https://cdn-icons-png.flaticon.com/512/1828/1828843.png" alt="maintenance" class="logo" />
    <h1>서비스 점검 중입니다</h1>
    <p>현재 더 나은 서비스를 위해 시스템 점검을 진행 중입니다.</p>
    <p class="time">점검 시간: 13:00 ~ 13:30</p>
    <p>불편을 드려 죄송합니다. 빠른 시간 내에 정상화하겠습니다.</p>
  </div>
</body>
</html>

```
<img width="923" alt="스크린샷 2025-04-24 오전 11 33 28" src="https://github.com/user-attachments/assets/70e7b6e7-b955-4744-b1b7-3974586bf340" />


---

## 4. 수동 롤백 전략

 현 프로젝트에서 배포 시 실수가 생기면 해결까지 시간이 필요하다. fallback.html 같은 공지를 오래 띄우기보단 서비스를 계속 제공하는게 더 좋으므로 롤백을 하여 dev에서의 작업 완료까지 서비스 띄워야 한다. 
 또한 각 파트 인원 부재 시 문제가 발생하면 즉시 해결을 할 수 없으므로 빠른 복구가 생명이다. 
 그러므로 디렉토리 이중화 방식을 사용하여 수동 롤백 전략을 세웠다.

### 4-1. **디렉토리 이중화 방식**

> 배포 시 기존 소스를 백업한 뒤 새로운 소스를 덮어쓰는 것이 아니라
> 
> 
> 폴더 구조를 나눠서 관리해 이전 버전으로 손쉽게 되돌릴 수 있도록 한다.
> 
> - rollback 계획은 **사전 압축 해제 및 이중 폴더 분리**로 대비
> - **심볼릭 링크 방식**은 중단 없이 빠른 전환 가능
> - 백업된 디렉토리는 N일 후 자동 정리하거나 관리자가 수동 정리

```
/home/ubuntu/app/
├── current/   ← 현재 실행 중인 버전 (symlink)
├── release_v1/  ← 이전 버전
├── release_v2/  ← 새로 배포될 버전
```

- 배포 스크립트는 `release_v2/`에 압축 해제 후
- `current` 심볼릭 링크를 `release_v2`로 변경하여 서비스를 전환

> 롤백 시에는 current를 다시 release_v1로 되돌리기만 하면 됨.
> 

```bash
ln -sfn /home/ubuntu/app/release_v1 /home/ubuntu/app/current
systemctl restart my-service  # 혹은 pm2 restart, nohup 실행
```

### 4-2. **수동 롤백 절차 서술**

| 단계 | 내용 |
| --- | --- |
| 1 | `release_현재버전/`을 `release_backup/`으로 백업 |
| 2 | `release_신규버전/`으로 `current` 링크 변경 |
| 3 | 배포 후 문제가 발생하면, `ln -sfn release_backup current`로 되돌림 |
| 4 | `systemctl restart` 또는 `pm2 restart`로 서비스 재기동 |
| 5 | 롤백 후 `release_문제있는버전/`은 보관 또는 삭제 |
- 스크립트 개요
    
    ```bash
    #!/bin/bash
    # 배포 경로
    APP_DIR="/home/ubuntu/app"
    NEW_RELEASE="release_v2"
    BACKUP_RELEASE="release_v1"
    
    # 백업
    mv $APP_DIR/current $APP_DIR/$BACKUP_RELEASE
    
    # 압축 해제
    unzip myapp_v2.zip -d $APP_DIR/$NEW_RELEASE
    
    # current 링크 변경
    ln -sfn $APP_DIR/$NEW_RELEASE $APP_DIR/current
    
    # 서비스 재시작
    systemctl restart myapp
    ```
    
    | 롤백 시에는 ln -sfn $APP_DIR/$BACKUP_RELEASE $APP_DIR/current 후 다시 재시작하면 됨
---
## 5. 결론

- 단순 수작업 방식으로 시작하되, 이후 자동화 및 확장 구조로 진화 가능성 확보
- Next.js + Spring + MySQL을 EC2에서 통합 운영하며, FastAPI 기반 AI 추론 서버는 GCE GPU 인스턴스로 분리 운영
- 비용 최적화 + 기술 실험 + 향후 확장 기반 확보라는 측면에서 Big Bang 구조는 초기 MVP에 적합한 방식