## 1. 클라우드의 필요성

 현재 본 프로젝트에서는 카카오테크 부트캠프 수강생 전용 커뮤니티 ‘KakaoBase’ 를 개발중이다. 수강생들에게 서비스를 배포하기 위해 필요한 자원들을 클라우드로 구축할 예정이다. 본 프로젝트에서 클라우드를 사용하는 이유는 다음과 같다.

- 팀 내에서 사용할 수 있는 하드웨어 부재
- 자원을 On-demand 로 필요한 만큼만 사용 가능

현 프로젝트는 빅뱅 배포를 통해 새로운 애플리케이션을 인스턴스에 모든 기능, 컴포넌트, 설정 등을 한 번에 올려, 단순하고 빠른 서비스를 목표로 했다.

---

## 2. 빅뱅 배포 방식

### 빅뱅 배포 방식 선택 이유

- 초기 사용자는 소수이며, 단순하고 쉬운 방법으로 배포 가능
- 예산 내에서 클라우드 사용 예정으로, 비용을 고려해 EC2 1대에서 Next.js + Spring + DB를 통합 운영하고, GPU가 필요한 AI만 GCP에서 분리 구성
- 초기에는 `dev`와 `prod` 포트를 분리하여 기능 개발과 운영 코드를 명확히 구분하였으며, 최대한 유연한 배포를 위해 EC2 내 실행 시, 병렬 테스트가 가능하도록 구성함.
- 로컬에서 `.jar`, `Next.js 빌드 결과`, `DB dump.sql` 등을 SFTP를 통해 EC2 인스턴스에 수동 전송하여 실행함.

### 2-1. 배포 플랫폼 선정 과정

월간 비용 비교 

1. 모든 구성 AWS 사용 시

| 항목 | 월간 비용 추정  |
| --- | --- |
| 프론트/백/DB<br>t3.medium<br>(CPU 2, RAM 4GiB) | $37.96 <br>($0.047/h) |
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
| 프론트/백/DB <br>t3.medium<br>(CPU 2, RAM 4GiB) | $37.96 ($0.047/h) |
| AI 서버 <br>n1-standard-2 <br>(CPU 2, RAM 8GiB)<br>+ T4(16GiB) 2개  | $441 ($0.604/h) |
| **총합** | $478.96 |
| **-$300 크레딧** | **$178.96** |


결론

AWS + GCP 사용시

- 모든 구성 AWS 사용 대비 $534.25 **절감**
- GCP 사용 대비 $26.09 **절감**
- $300 크레딧이 나오므로 AWS + GCP 활용과 적절한 시간 배분이 가장 효율적

---

## 3. 인프라 구성도

```
nginx
/etc/nginx/sites-available/default 

[AWS EC2]
  ├── Nginx (80) 포트 포워딩
  │   ├── /               → Next.js (prod)      → localhost:3000
  │   ├── /dev            → Next.js (dev)       → localhost:3001
  │   ├── /api            → Spring Boot (prod)  → localhost:8080
  │   ├── /dev-api        → Spring Boot (dev)   → localhost:8081
  │   └── /ai             → FastAPI (prod)      → http://<GCE-IP>:5000
  │       /dev-ai         → FastAPI (dev)       → http://<GCE-IP>:5001
  └─── MySQL
     ├── myapp_prod (DB for prod)
     └── myapp_dev  (DB for dev)
  
  [GCP GCE (GPU)]
  ├── FastAPI (prod model)   → port 5000
  └── FastAPI (dev model)    → port 5001
```
![0417 drawio](https://github.com/user-attachments/assets/f4306fca-5eb9-4353-9791-314bde9116c9)



### 3-1. 배포 절차 및 역할

- 배포 전 해야할 것
    - EC2, GCE 인스턴스 생성 및 외부 IP 설정 확인
    - 포트: EC2 80/22/443 열기, GCE 5000 방화벽 허용
    - FastAPI 서버 URL을 Spring에서 접근 가능하도록 환경변수 설정
    - DB 등 외부 의존 서비스 사전 연결 확인

- 배포 절차

| hazel.kim(김희재)  | 백엔드 담당/ AI 담당 |
| --- | --- |
| marcello.lee(이정민) | 프론트 담당/ AI 담당 |

| 단계 | 작업 내용 | 명령어 / 도구 |
|------|------------|----------------|
| 1 | EC2/GCE 접속 전 상태 확인 | `ssh ubuntu@<EC2-IP>`<br>`ssh ubuntu@<GCE-IP>` |
| 2 | 로컬에서 Spring, Next.js 빌드 | `cd spring-app`<br>`./gradlew clean bootJar`<br>`cd ../next-app`<br>`npm install`<br>`npm run build` |
| 3 | 빌드 결과 및 SQL 파일 서버 전송 | `sftp ubuntu@<EC2-IP>`<br>`put build/libs/app.jar` `put -r .next/` `put dump.sql` |
| 4 | EC2에서 DB 복원 | `mysql -u root -p`<br>`CREATE DATABASE mydb;`<br>`mysql -u root -p mydb < /home/ubuntu/app/dump.sql` |
| 5 | EC2에서 Spring 실행 (prod 기준) | `cd /home/ubuntu/app'<br>'nohup java -jar -Dspring.profiles.active=prod app.jar > spring.log 2>&1 &` |
| 6 | EC2에서 Next.js 실행 (3000 포트) | `cd /home/ubuntu/app/front'<br>'npm install'<br>'PORT=3000 npm start &` |
| 7 | Nginx 설정 확인 및 재시작 | `sudo vim /etc/nginx/sites-available/default` <br> `sudo nginx -t` <br> `sudo systemctl restart nginx` |
| 8 | GCE 접속 후 FastAPI 실행 | `ssh ubuntu@<GCE-IP>'<br>'cd ai-app && uvicorn app:app --host 0.0.0.0 --port 5000 --reload &` |
| 9 | 전체 서비스 정상 작동 확인 | 접속: `http://<EC2-IP>/`, `/api`, `/ai`<br>로그 확인: `tail -f spring.log` |

---

## 4. 수작업 빅뱅 배포의 한계 및 개선 방안

| 구분 | 현재 상황 | 확장 시 문제 | 개선 방안 |
| --- | --- | --- | --- |
| **사용자 수** | 내부 테스트(부하테스트) or    소규모 사용자 대상 MVP | 서비스 확장에 따른 사용자 수 소폭 증가에도 트래픽 병목 가능성 있음. 재배포 번거로움 | Auto Scaling 활용 및 인프라 리소스 확장 설계 |
| 협업 문제 | FE, BE, AI 각 파트 내에서 개발 시 코드 충돌 발생 가능성 있지만 초기 단계라 업데이트 항목 적음 | 확장 시 매번 충돌 해결 번거로움 | CI/CD 자동화 및 모놀리식 구조에서 분산 아키텍처 전환 |
| **배포 실수 리스크** | 주 1~2회 배포이므로 실수 가능성 적음. | 배포 주기 짧아질 시 인프라 인원 사이 배포 실수 가능성 있음 | GitHub Actions 기반 자동화된 빌드/배포 파이프라인 구성 |
| **로그/모니터링** | `tail -f`, `top`, `ps` 등으로 수동 확인 | 운영 안정성을 위한 통합 모니터링 점점 번거로워짐 | CloudWatch 및 Stackdriver 연동을 통한 통합 로그 수집 및 시각화 |
| 다운 타임 | 단순한 구조로 빠른 재시작 가능 | 다운타임 시 무중단 배포가 불가능하여 추후 사용자 불편 사항 발생 및 번거로움 | 무중단 배포 및 롤백이 가능한 Blue-Green 또는 Canary 배포 도입 |

---

## 5. 결론

- 단순 수작업 방식으로 시작하되, 이후 자동화 및 확장 구조로 진화 가능성 확보
- Next.js + Spring + MySQL을 EC2에서 통합 운영하며, FastAPI 기반 AI 추론 서버는 GCE GPU 인스턴스로 분리 운영
- 비용 최적화 + 기술 실험 + 향후 확장 기반 확보라는 측면에서 Big Bang 구조는 초기 MVP에 적합한 방식