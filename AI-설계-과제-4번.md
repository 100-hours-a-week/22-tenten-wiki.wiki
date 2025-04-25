# MCP 통합을 위한 LangChain 및 LangGraph 활용 가이드

## MCP와 LangChain/LangGraph 통합 비교

MCP(Model Context Protocol)를 통해 외부 도구와: LLM을 연결할 때 LangChain이나 LangGraph를 활용하면 개발 효율성과 시스템 확장성을 크게 향상시킬 수 있습니다. 두 프레임워크는 각각 다음과 같은 특징과 장점이 존재

| 특성 | LangChain | LangGraph |
|------|-----------|-----------|
| **주요 특징** | 선형적인 체인 구성, 다양한 컴포넌트 제공 | 비선형적 그래프 기반 워크플로우, 상태 관리 기능 |
| **적합한 사용 사례** | 단순~중간 복잡도의 작업 흐름 | 복잡한 의사결정이 필요한 작업 흐름 |
| **학습 곡선** | 중간 | 높음 |
| **커뮤니티 지원** | 매우 활발함 | 성장 중 |
| **MCP 통합 용이성** | 높음 (내장 도구 활용 가능) | 매우 높음 (복잡한 도구 조합에 적합) |

**권장 선택**: KakaoBase의 경우, 다음 이유로 **LangGraph**가 더 효율적:
- 소셜봇 기능은 다양한 상황에 따른 분기 처리가 필요함
- 유튜브 자막 추출 후 요약 과정에서 필요시 추가 컨텍스트 검색이 필요할 수 있음
- 향후 확장 가능성을 고려할 때 그래프 기반 접근법이 더 유연함

## AI 추론 흐름도 (LangGraph 기반)

```mermaid
graph TD
    A[입력 메시지 수신] --> B{메시지 유형 판단}
    B -->|유튜브 링크 포함| C[유튜브 자막 추출 노드]
    B -->|일반 게시글| J[일반 응답 노드]
    B -->|소셜봇 스케줄링| D{시간대 확인}
    
    C --> E[자막 처리 및 요약 노드]
    E --> F{추가 정보 필요?}
    F -->|Yes| G[검색 노드]
    F -->|No| H[최종 요약 노드]
    G --> H
    
    D -->|오전| I1[날씨 정보 요청 노드]
    D -->|점심| I2[IT 뉴스 검색 노드]
    
    I1 --> K1[날씨 기반 콘텐츠 생성 노드]
    I2 --> K2[뉴스 요약 콘텐츠 생성 노드]
    
    H --> L[응답 포맷팅]
    J --> L
    K1 --> L
    K2 --> L
    
    L --> M[최종 출력]
```

### 노드별 작동 방식

1. **입력 메시지 수신**: 사용자 요청 또는 시스템 스케줄링 이벤트 처리
2. **메시지 유형 판단**: 입력을 분석하여 적절한 처리 경로 결정
3. **유튜브 자막 추출 노드**: MCP를 통해 YouTube API 호출
4. **자막 처리 및 요약 노드**: 자막을 청크로 분할하고 LLM으로 초기 요약 생성
5. **추가 정보 필요 여부 판단**: 요약 품질 향상을 위해 추가 정보가 필요한지 결정
6. **검색 노드**: 필요시 관련 정보를 검색 도구로 획득
7. **최종 요약 노드**: 모든 정보를 종합하여 최종 요약 생성
8. **날씨/뉴스 정보 요청 노드**: 각 도구를 MCP를 통해 호출
9. **콘텐츠 생성 노드**: 획득한 정보를 바탕으로 소셜봇 게시글 작성
10. **응답 포맷팅**: 최종 출력을 적절한 형식으로 변환
11. **최종 출력**: 결과를 사용자에게 전달하거나 데이터베이스에 저장

## 체인 내 사용된 도구 및 외부 리소스

| 도구/리소스 | 활용 방법 | 통합 방식 |
|------------|----------|----------|
| **YouTube 자막 API** | 영상 자막 추출 및 전처리 | MCP + LangGraph `YouTubeTranscriptNode` |
| **Open Weather API** | 실시간 날씨 정보 획득 | MCP + LangGraph `WeatherInfoNode` |
| **News API** | IT 관련 최신 뉴스 검색 | MCP + LangGraph `NewsSearchNode` |
| **Google Search API** | 추가 배경 지식 검색 | LangGraph `GoogleSearchNode` |
| **텍스트 청크 분석기** | 긴 자막을 의미 단위로 분할 | LangGraph 내장 `TextSplitterNode` |
| **임베딩 데이터베이스** | 중요 정보 임시 저장 및 검색 | Chroma DB + `VectorStoreNode` |

### 도구별 활용 사례

#### YouTube 자막 도구
- **입력**: 유튜브 URL
- **처리**: 자막 추출, 언어 감지, 청크 분할
- **출력**: 처리된 자막 텍스트
- **특이사항**: 지원 언어 확인 및 자동 번역 기능 포함

#### 날씨 정보 도구
- **입력**: 위치 정보(도시명 또는 좌표)
- **처리**: 현재 날씨, 온도, 습도 등 정보 획득
- **출력**: 포맷팅된 날씨 정보
- **특이사항**: 위치 기반 자동 추천 로직 포함

#### IT 뉴스 검색 도구
- **입력**: 검색 키워드, 결과 수, 정렬 방식
- **처리**: 관련 뉴스 수집 및 관련성 점수 계산
- **출력**: 구조화된 뉴스 정보 목록
- **특이사항**: 뉴스 중복 제거 및 신뢰도 평가 기능 포함

## 실제 구현 코드 예시

### 1. LangGraph 워크플로우 정의

```python
from langgraph.graph import Graph, END
from langgraph.prebuilt import ToolNode, LLMNode, StateNode
import chainlit as cl
from typing import Dict, Any, TypedDict, List, Literal

# 상태 정의
class YouTubeState(TypedDict):
    url: str
    transcripts: str
    summary: str
    need_more_info: bool
    additional_info: str
    final_output: str

# 노드 정의
def youtube_transcript_extractor(state: YouTubeState) -> YouTubeState:
    """MCP를 통해 유튜브 자막을 추출하는 노드"""
    url = state["url"]
    
    # MCP를 통한 YouTube 자막 추출 도구 호출
    response = call_mcp_tool(
        tool_name="get_transcripts",
        parameters={"url": url, "lang": "ko", "enableParagraphs": True}
    )
    
    return {"transcripts": response["result"]}

def summarize_transcript(state: YouTubeState) -> YouTubeState:
    """자막을 요약하는 LLM 노드"""
    transcripts = state["transcripts"]
    
    # 자막 청크 분할
    chunks = split_text(transcripts, chunk_size=4000, overlap=200)
    
    # 각 청크 요약
    summaries = []
    for chunk in chunks:
        summary = call_llm(
            prompt=f"다음 유튜브 영상 자막의 일부를 요약해주세요:\n\n{chunk}",
            model="llama3-alpha-ko-8b"
        )
        summaries.append(summary)
    
    # 전체 요약 결합
    combined_summary = "\n\n".join(summaries)
    final_summary = call_llm(
        prompt=f"다음은 유튜브 영상 자막의 부분 요약들입니다. 이를 하나의 일관된 요약으로 만들어주세요:\n\n{combined_summary}",
        model="llama3-alpha-ko-8b"
    )
    
    # 추가 정보 필요 여부 판단
    need_more = call_llm(
        prompt=f"다음 요약에서 불명확하거나 추가 정보가 필요한 부분이 있나요? '예' 또는 '아니오'로 대답해주세요:\n\n{final_summary}",
        model="llama3-alpha-ko-8b"
    )
    
    return {
        "summary": final_summary,
        "need_more_info": "예" in need_more.lower()
    }

def search_additional_info(state: YouTubeState) -> YouTubeState:
    """필요시 추가 정보를 검색하는 노드"""
    summary = state["summary"]
    
    # 검색 쿼리 생성
    query = call_llm(
        prompt=f"다음 유튜브 영상 요약에서 추가 정보가 필요한 주제에 대한 검색어를 생성해주세요:\n\n{summary}",
        model="llama3-alpha-ko-8b"
    )
    
    # Google 검색 수행 (MCP 도구)
    search_results = call_mcp_tool(
        tool_name="google_search",
        parameters={"query": query, "limit": 3}
    )
    
    return {"additional_info": search_results["result"]}

def generate_final_output(state: YouTubeState) -> YouTubeState:
    """최종 출력을 생성하는 노드"""
    summary = state["summary"]
    additional_info = state.get("additional_info", "")
    
    if additional_info:
        final_output = call_llm(
            prompt=f"다음은 유튜브 영상의 요약입니다:\n\n{summary}\n\n다음은 관련 추가 정보입니다:\n\n{additional_info}\n\n이 두 정보를 결합하여 풍부하고 정확한 최종 요약을 작성해주세요.",
            model="llama3-alpha-ko-8b"
        )
    else:
        final_output = summary
    
    return {"final_output": final_output}

# 조건 라우터
def router(state: YouTubeState) -> str:
    if state.get("need_more_info", False):
        return "search_info"
    else:
        return "generate_output"

# 그래프 정의
workflow = Graph()

# 노드 추가
workflow.add_node("extract_transcript", youtube_transcript_extractor)
workflow.add_node("summarize", summarize_transcript)
workflow.add_node("search_info", search_additional_info)
workflow.add_node("generate_output", generate_final_output)

# 엣지 연결
workflow.add_edge("extract_transcript", "summarize")
workflow.add_conditional_edges("summarize", router, {
    "search_info": "search_info",
    "generate_output": "generate_output"
})
workflow.add_edge("search_info", "generate_output")
workflow.add_edge("generate_output", END)

# 컴파일
youtube_summary_chain = workflow.compile()
```

### 2. MCP 클라이언트 통합 코드

```python
import json
import subprocess
from typing import Dict, Any, Optional

def call_mcp_tool(tool_name: str, parameters: Dict[str, Any]) -> Dict[str, Any]:
    """MCP를 통해 외부 도구를 호출하는 함수"""
    
    # 도구 유형에 따른 MCP 서버 정보 매핑
    MCP_SERVERS = {
        "get_transcripts": {
            "command": "python",
            "args": ["./servers/youtube_server.py"]
        },
        "get_weather": {
            "command": "python",
            "args": ["./servers/weather_server.py"]
        },
        "search_news": {
            "command": "python", 
            "args": ["./servers/news_server.py"]
        },
        "google_search": {
            "command": "python",
            "args": ["./servers/search_server.py"]
        }
    }
    
    if tool_name not in MCP_SERVERS:
        raise ValueError(f"Unknown tool: {tool_name}")
    
    server_info = MCP_SERVERS[tool_name]
    
    # MCP 요청 메시지 생성
    request = {
        "type": "tool_call",
        "tool_name": tool_name,
        "parameters": parameters
    }
    
    # MCP 서버 프로세스 실행
    process = subprocess.Popen(
        [server_info["command"]] + server_info["args"],
        stdin=subprocess.PIPE,
        stdout=subprocess.PIPE,
        stderr=subprocess.PIPE,
        text=True
    )
    
    # 요청 전송 및 응답 수신
    stdout, stderr = process.communicate(input=json.dumps(request))
    
    if stderr:
        raise RuntimeError(f"MCP server error: {stderr}")
    
    response = json.loads(stdout)
    
    if response.get("type") == "error":
        raise RuntimeError(f"Tool execution error: {response.get('message')}")
    
    return response
```

### 3. 소셜봇 날씨 게시글 생성 워크플로우

```python
# 소셜봇 날씨 정보 게시글 생성 그래프
def weather_content_generator(state: Dict[str, Any]) -> Dict[str, Any]:
    """날씨 정보를 가져와 복장 추천 게시글을 생성하는 노드"""
    location = state.get("location", "서울")
    
    # MCP를 통한 날씨 정보 획득
    weather_info = call_mcp_tool(
        tool_name="get_weather",
        parameters={"city": location}
    )
    
    weather_text = weather_info["result"]
    
    # 날씨 기반 복장 추천 생성
    recommendation = call_llm(
        prompt=f"오늘 {location}의 날씨는 {weather_text}입니다. 이런 날씨에 적합한 복장을 추천해주세요. IT 전문가들을 위한 커뮤니티에 게시할 내용입니다.",
        model="llama3-alpha-ko-8b"
    )
    
    # 최종 게시글 생성
    post_content = f"☀️ 오늘의 날씨와 복장 추천 ☀️\n\n{location} 날씨: {weather_text}\n\n{recommendation}\n\n오늘도 좋은 하루 되세요! 👍"
    
    return {
        "post_type": "weather",
        "post_content": post_content
    }

# 소셜봇 뉴스 게시글 생성 그래프도 유사한 방식으로 구현
```

## 멀티스텝 체인 도입의 장점과 서비스 연관성

### 장점

1. **정확도 향상**
   - 단계별 처리로 각 단계에서 최적화된 결과 도출
   - 중간 검증 단계를 통한 오류 감소
   - 예: 유튜브 요약 시 추가 정보가 필요한 경우에만 검색 수행

2. **복잡한 작업 자동화**
   - 여러 도구를 상황에 맞게 동적으로 조합
   - 조건부 실행 흐름으로 상황별 최적 처리
   - 예: 날씨에 따른 다양한 복장 추천 분기 처리

3. **유지보수성 향상**
   - 각 노드가 단일 책임을 가져 디버깅 용이
   - 특정 기능만 교체/개선 가능
   - 예: 자막 추출 로직만 개선하거나 요약 프롬프트만 수정 가능

4. **확장성 확보**
   - 새로운 도구나 단계를 쉽게 추가
   - 기존 워크플로우를 재사용하여 새 기능 구현
   - 예: 번역 도구를 추가하여 다국어 지원 확장

### 서비스 기능과의 연관성

1. **유튜브 자막 요약 기능**
   - **연관성**: 복잡한 영상 내용을 간결하게 요약하여 사용자 시간 절약
   - **장점**: 필요시에만 추가 검색을 수행하여 정확도와 효율성 균형
   - **사용자 가치**: 링크만 공유해도 주요 내용을 빠르게 파악 가능

2. **소셜봇 날씨 기반 게시글**
   - **연관성**: 실용적인 정보 제공으로 커뮤니티 활성화
   - **장점**: 날씨 데이터와 LLM 추천을 자연스럽게 결합
   - **사용자 가치**: 매일 다른 맞춤형 콘텐츠로 지속적 참여 유도

3. **소셜봇 IT 뉴스 게시글**
   - **연관성**: IT 전문가 커뮤니티에 가치 있는 정보 제공
   - **장점**: 뉴스 수집, 선별, 요약, 의견 추가까지 자동화
   - **사용자 가치**: 최신 기술 동향을 효율적으로 파악 가능

## 구현 시 고려사항 및 최적화 전략

1. **메모리 관리**
   - 장문의 유튜브 자막 처리 시 메모리 사용량 최적화
   - 대용량 데이터는 Redis나 외부 스토리지 활용

2. **에러 처리 및 재시도 메커니즘**
   - 외부 API 호출 실패 시 우아한 실패 처리
   - 중요 단계에 재시도 로직 구현

3. **성능 최적화**
   - 병렬 처리 가능한 노드는 동시 실행
   - 결과 캐싱으로 중복 계산 방지

4. **모니터링 및 로깅**
   - 각 단계별 성공/실패 및 처리 시간 기록
   - 전체 워크플로우 시각화 도구 구현