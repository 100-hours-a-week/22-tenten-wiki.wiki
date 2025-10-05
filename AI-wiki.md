# ✨KakaoBase AI wiki page

> [!NOTE] 
> 이 페이지는 KakaoBase 프로젝트를 진행하면서 서비스 배포 기록을 정리한 메인 페이지입니다.<br>
> KakaoBase에 사용된 AI 기능의 기획, 설계, 배포, 운영을 통한 유저 피드백 반영 등 전반적인 내용을 확인할 수 있습니다.

## 목차
- [✨KakaoBase AI wiki page](#-kakaobase-ai-wiki-page)
  * [멤버](#멤버)
  * [기획](#기획)
  * [설계](#설계)
    + [설계 추가 고려사항](#설계-추가-고려사항)
  * [배포 요약](#배포-요약)
  * [배포 별 기술 선정](#배포-별-기술-선정)
    + [v1.0](#v10)
    + [v1.5](#v15)
    + [v2.0](#v20)
    + [v3.0](#v30)


## 멤버
| 이름 | 메인 개발 기능 | 깃허브 링크 |
|---|---|---|
| astra.ka(가을)   | 소셜봇 roro.bot  | [Link](https://github.com/kaeul1020)  |
| dobby.choi(최우성)  | 유튜브 영상 요약  | [Link](https://github.com/WooSungChoi99)  |

<div align="right">
  <a href="#top"><b>⏫Top</b></a>
</div>


## 기획 
기획은 `Sprint 1` 기간동안 진행되었습니다.
- 기능별 설명
  - [소셜봇 roro.bot 기획](https://github.com/100-hours-a-week/22-tenten-wiki/wiki/%5B%EA%B8%B0%ED%9A%8D%5D-%EC%86%8C%EC%85%9C%EB%B4%87-roro.bot)
  - 유튜브 영상 요약 기획

<div align="right">
  <a href="#top"><b>⏫Top</b></a>
</div>

## 설계
설계는 `Sprint 2` 기간동안 진행되었습니다.
1. [API 설계](https://github.com/100-hours-a-week/22-tenten-wiki/wiki/%EC%84%A4%EA%B3%84-%EB%8B%A8%EA%B3%84-1:-%EB%AA%A8%EB%8D%B8-API-%EC%84%A4%EA%B3%84)
2. [모델 추론 성능 최적화](https://github.com/100-hours-a-week/22-tenten-wiki/wiki/%EC%84%A4%EA%B3%84-%EB%8B%A8%EA%B3%84-2-:-%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)
3. [서비스 아키텍처 모듈](https://github.com/100-hours-a-week/22-tenten-wiki/wiki/%EC%84%A4%EA%B3%84-%EB%8B%A8%EA%B3%84-3:-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88)
4. [LangChain 기반 멀티스텝 AI 구현 검토](https://github.com/100-hours-a-week/22-tenten-wiki/wiki/%EC%84%A4%EA%B3%84-%EB%8B%A8%EA%B3%84-4:-LangChain-%EA%B8%B0%EB%B0%98-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0)
5. [RAG (Retrieval Augmented Generation) 적용 고려](https://github.com/100-hours-a-week/22-tenten-wiki/wiki/%EC%84%A4%EA%B3%84-%EB%8B%A8%EA%B3%84-5:-RAG-(Retrieval-Augmented-Generation)-%EC%A0%81%EC%9A%A9-%EA%B3%A0%EB%A0%A4)
6. [MCP (모델 컨텍스트 프로토콜) 활용 설계](https://github.com/100-hours-a-week/22-tenten-wiki/wiki/%EC%84%A4%EA%B3%84-%EB%8B%A8%EA%B3%84-6:-MCP-(%EB%AA%A8%EB%8D%B8-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8-%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C)-%ED%99%9C%EC%9A%A9-%EC%84%A4%EA%B3%84)
7. [서비스 모니터링 설계](https://github.com/100-hours-a-week/22-tenten-wiki/wiki/%EC%84%A4%EA%B3%84-%EB%8B%A8%EA%B3%84-7:-%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84)


### 설계 추가 고려사항
- [KakaoBase 서비스에서 FastAPI를 선택한 이유](https://github.com/100-hours-a-week/22-tenten-wiki/wiki/Kakaobase-%EC%84%9C%EB%B9%84%EC%8A%A4%EC%97%90%EC%84%9C-FastAPI%EB%A5%BC-%EC%84%A0%ED%83%9D%ED%95%9C-%EC%9D%B4%EC%9C%A0)

<div align="right">
  <a href="#top"><b>⏫Top</b></a>
</div>

## 배포 요약
- [**v1.0**](#v10) : 설계 기반 MVP 구현
- [**v1.5**](#v15) : Llama-3-Alpha-Ko-8B-Instruct(4bit 양자화) -> Gemini 2.0 flash API로 변경
- [**v2.0**](#v20) : Base LLM 재선정과 PEFT(LoRA). 모델 변경
- [**v3.0**](#v30) : SSE로 소셜봇 채팅 구현

<div align="right">
  <a href="#top"><b>⏫Top</b></a>
</div>

## 배포 별 기술 선정
### v1.0 
- **기간** : `Sprint 3, 4`
- **구현 기능**
  - 소셜봇 roro.bot : 소셜봇이 게시물 작성
  - 유튜브 영상 요약 : 영상 자막 기반 자동 요약
- **Base LLM** : `Llama-3-Alpha-Ko-8B-Instruct_4bit`
  - [KoMT-Bench 기반 한국어 LLM 성능 평가 프로젝트 v1.0](https://github.com/100-hours-a-week/22-tenten-wiki/wiki/Base-LLM(Llama%E2%80%903%E2%80%90Alpha%E2%80%90Ko%E2%80%908B%E2%80%90Instruct%E2%80%904bit)-%EC%84%A0%ED%83%9D%EC%9D%B4%EC%9C%A0)
  - [LLM 모델 크기에 따른 GPU 선정 방법](https://github.com/100-hours-a-week/22-tenten-wiki/wiki/LLM-%EB%AA%A8%EB%8D%B8-%ED%81%AC%EA%B8%B0%EC%97%90-%EB%94%B0%EB%A5%B8-GPU-%EC%84%A0%EC%A0%95-%EB%B0%A9%EB%B2%95)
- **모델 추론 엔진** : `vLLM`
  - [vLLM 선택 이유](https://github.com/100-hours-a-week/22-tenten-wiki/wiki/vLLM-%EC%84%A0%ED%83%9D-%EC%9D%B4%EC%9C%A0)
- **외부 GPU** : `Colab`+`vLLM`+`Ngrok`
  - 이용 이유 : 한정된 GCP 크래딧으로 인해, 배포 전 테스트용으로 Colab과 연결함.
  - 세부 사항 : Ngrok을 사용해 Colab 인스턴스에 vLLM 서버를 임시로 띄움, 내부 FastAPI 서버와 터널링을 통해 연결
- **Troubleshooting**
  - [Swagger UI로 테스트했을 때 404에러 발생](https://github.com/100-hours-a-week/22-tenten-ai/issues/60)
  - [FE(AWS)-BE(AWS)-AI(GCP) 통신 안됨](https://github.com/100-hours-a-week/22-tenten-ai/issues/87)
  - [FE(AWS)-BE(AWS)-AI(GCP) 유튜브 요약기능 응답 에러](https://github.com/100-hours-a-week/22-tenten-ai/issues/88)
  - [클라우드 환경에서의 유투브 자막 IP 밴 해결](https://github.com/100-hours-a-week/22-tenten-ai/issues/100)

<div align="right">
  <a href="#top"><b>⏫Top</b></a>
</div>


### v1.5 
- **기간** : `Sprint 4`
- **Base LLM** : `Gemini 2.0 Flash API`
  - 선정이유 : [Gemini API 도입 과정](https://github.com/100-hours-a-week/22-tenten-wiki/wiki/Base-LLM(Gemini-API))
- **Troubleshooting**
  - [Gemini API 관련 라이브러리 충돌 문제](https://github.com/100-hours-a-week/22-tenten-ai/issues/118)
  - [디스코드 webhook 유출](https://github.com/100-hours-a-week/22-tenten-ai/issues/122)

<div align="right">
  <a href="#top"><b>⏫Top</b></a>
</div>

### v2.0
- **기간** : `Sprint 5, 6`
- **구현 기능**
  - 소셜봇 roro.bot : 대댓글 작성
- **Base SLM** : `HyperCLOVAX-SEED-Text-Instruct-1.5B`
  - 모델 성능 평가 관련 발표자료 : [LLM으로 SLM 평가하기 ‐ 카카오테크 부트캠프 2기 발표동아리](https://github.com/100-hours-a-week/22-tenten-wiki/wiki/LLM%EC%9C%BC%EB%A1%9C-SLM-%ED%8F%89%EA%B0%80%ED%95%98%EA%B8%B0-%E2%80%90-%EC%B9%B4%EC%B9%B4%EC%98%A4%ED%85%8C%ED%81%AC-%EB%B6%80%ED%8A%B8%EC%BA%A0%ED%94%84-2%EA%B8%B0-%EB%B0%9C%ED%91%9C%EB%8F%99%EC%95%84%EB%A6%AC)
- **SLM 응답 제어** : `LangGraph` 도입
- **Troubleshooting**
  - [유튜브 영상에서 빈 자막을 불러오는 이슈](https://github.com/100-hours-a-week/22-tenten-ai/issues/130)
  - [API-DEV 모드 소셜봇 대댓글 기능 정상화](https://github.com/100-hours-a-week/22-tenten-ai/issues/150)

<div align="right">
  <a href="#top"><b>⏫Top</b></a>
</div>

### v3.0 
- **기간** : `Sprint 7, 8`
- **구현 기능**
  - 소셜봇 roro.bot : 유저-소셜봇 일대일 채팅
- **실시간 통신 기법** : `SSE(Server-Sent Events)`
- **대화형 LLM 프레임워크** : `LangChain`
- **Discussion**
  - [Spring Boot와 FastAPI간 SSE 통신방식](https://github.com/100-hours-a-week/22-tenten-ai/issues/173)
- **Study**
  - [[velog] FastAPI, Uvicorn, Event Loop](https://velog.io/@kaeul_1/fastapi-uvicorn-event-loop)
  - [[velog] 왜 SSE로 통신할 때 JSON String이 오지?](https://velog.io/@kaeul_1/%EC%99%9C-SSE%EB%A1%9C-%ED%86%B5%EC%8B%A0%ED%95%A0-%EB%95%8C-JSON-String%EC%9D%B4-%EC%98%A4%EC%A7%80)

<div align="right">
  <a href="#top"><b>⏫Top</b></a>
</div>