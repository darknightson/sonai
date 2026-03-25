# SONAI - 개인 AI 비서 아키텍처 설계서

> **프로젝트명**: SONAI (손 AI)
> **목표**: 텔레그램 기반 개인 AI 비서 MVP
> **기술 스택**: Python (FastAPI) + Claude/OpenAI API + Telegram Bot API
> **작성일**: 2026-03-25
> **작성자**: Son Sung + Claude Opus 4.6

---

## 1. 핵심 개념 정리 (공부용)

### Agent (에이전트)란?
LLM + 판단력 + 실행력의 조합이다.
단순 챗봇은 "질문 → 답변"으로 끝나지만,
Agent는 "질문 → 판단 → 도구 실행 → 결과 확인 → 다음 행동 결정"의 루프를 돈다.

```
[사용자] "내일 비 오면 우산 챙기라고 알려줘"
         ↓
[Agent 판단] "날씨 확인이 필요하다" → weather_tool 호출
         ↓
[Tool 실행] 날씨 API → "내일 비 확률 80%"
         ↓
[Agent 판단] "비 온다 → 알림 예약 필요" → scheduler_tool 호출
         ↓
[Tool 실행] 크론 등록 → 내일 오전 7시 알림
         ↓
[Agent 응답] "내일 비 예보라 오전 7시에 알려드릴게요"
```

이 전체 과정이 한 번의 대화에서 자동으로 일어난다.

### Tool (도구)란?
Agent의 손발이다. LLM 혼자서는 텍스트만 생성할 수 있다.
Tool을 붙이면 실제 세상과 상호작용한다.

```python
# Tool 정의 예시 - Claude API의 Tool Use
tools = [
    {
        "name": "get_weather",           # 도구 이름
        "description": "특정 도시의 날씨를 조회한다",  # LLM이 읽고 언제 쓸지 판단
        "input_schema": {                # 입력 파라미터
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "도시명"}
            }
        }
    }
]
```

**성, 이거 기억해**: Tool의 description을 잘 쓰는 게 핵심이다.
LLM은 이 description을 읽고 "이 도구를 지금 써야 하나?"를 판단한다.
description이 모호하면 엉뚱한 타이밍에 도구를 쓰거나 안 쓴다.

### Skill (스킬)이란?
Tool + 프롬프트 + 실행 로직이 패키징된 것이다.
Tool이 "망치"라면, Skill은 "못 박는 방법 매뉴얼 + 망치 + 못"을 합친 것이다.

```
Skill: "뉴스 브리핑"
├── 프롬프트: "최신 뉴스를 검색하고 3줄로 요약해라"
├── Tool: web_search (뉴스 검색)
├── Tool: summarize (요약)
└── 출력 포맷: "📰 [카테고리] 제목 - 요약"
```

**성, 이럴 때 Skill을 쓰면 좋아**:
- 반복되는 작업 패턴이 있을 때 (매일 아침 뉴스 브리핑)
- 여러 Tool을 순서대로 조합해야 할 때 (검색 → 요약 → 포맷팅)
- 다른 사람(또는 미래의 나)도 같은 작업을 쓸 때

### MCP (Model Context Protocol)란?
Tool을 표준화된 방식으로 연결하는 프로토콜이다.
각 서비스(Gmail, Calendar, Slack 등)가 MCP 서버를 제공하면,
Agent는 MCP 클라이언트로 연결만 하면 된다.
USB처럼 꽂으면 바로 쓸 수 있는 표준 규격이라고 생각하면 된다.

```
[SONAI Agent]
    ├── MCP Client ──→ [Gmail MCP Server]     → 이메일 읽기/보내기
    ├── MCP Client ──→ [Calendar MCP Server]  → 일정 조회/등록
    └── MCP Client ──→ [Custom MCP Server]    → 내가 만든 도구
```

**성, 이거 중요**: 성이 Claude 커리큘럼에서 MCP 배우고 있잖아.
SONAI에 MCP를 적용하면, 나중에 새 서비스 연동할 때
코드 수정 없이 MCP 서버만 추가하면 된다.
이게 OpenClaw가 20개 넘는 채널을 지원할 수 있는 이유이기도 하다.

---

## 2. 시스템 아키텍처

```
┌─────────────────────────────────────────────────┐
│                    사용자                         │
│              (텔레그램 메시지)                      │
└──────────────────┬──────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────┐
│            Channel Layer (채널 레이어)             │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐   │
│  │ Telegram  │  │ Discord   │  │ KakaoTalk │   │
│  │ Adapter   │  │ Adapter   │  │ Adapter   │   │
│  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘   │
│        └───────────────┼───────────────┘         │
│                        ▼                         │
│              Unified Message Bus                 │
└──────────────────┬──────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────┐
│            Core Engine (핵심 엔진)                │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │          Agent Orchestrator              │   │
│  │  (어떤 Skill을 쓸지 판단하는 두뇌)         │   │
│  └──────────────────┬───────────────────────┘   │
│                     │                            │
│         ┌───────────┼───────────┐                │
│         ▼           ▼           ▼                │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│  │ LLM      │ │ Tool     │ │ Memory   │        │
│  │ Provider │ │ Registry │ │ Manager  │        │
│  │ (Claude/ │ │ (도구    │ │ (대화    │        │
│  │  OpenAI) │ │  저장소)  │ │  기억)   │        │
│  └──────────┘ └──────────┘ └──────────┘        │
└──────────────────┬──────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────┐
│            Skill Layer (스킬 레이어)              │
│                                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│  │ 뉴스     │ │ 일정     │ │ 번역     │        │
│  │ 브리핑   │ │ 관리     │ │          │        │
│  └──────────┘ └──────────┘ └──────────┘        │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│  │ 코드     │ │ 파일     │ │ 커스텀   │        │
│  │ 리뷰     │ │ 관리     │ │ 스킬     │        │
│  └──────────┘ └──────────┘ └──────────┘        │
└─────────────────────────────────────────────────┘
```

**설계 포인트 (성, 여기 주목)**:
- Channel Layer를 분리해놨기 때문에, 텔레그램으로 MVP 만들고
  나중에 카카오톡/디스코드를 Adapter만 추가해서 붙일 수 있다.
- LLM Provider도 분리해서, Claude ↔ OpenAI를 설정 한 줄로 바꿀 수 있다.
- Skill은 플러그인처럼 독립적이라, 새 기능 추가할 때 기존 코드를 안 건드린다.

---

## 3. 디렉토리 구조

```
sonai/
├── README.md
├── pyproject.toml              # 의존성 관리
├── .env.example                # API 키 템플릿
│
├── sonai/                      # 메인 패키지
│   ├── __init__.py
│   ├── main.py                 # FastAPI 앱 진입점
│   ├── config.py               # 설정 관리
│   │
│   ├── core/                   # 핵심 엔진
│   │   ├── __init__.py
│   │   ├── agent.py            # Agent Orchestrator (두뇌)
│   │   ├── llm_provider.py     # LLM 추상화 (Claude/OpenAI 스위칭)
│   │   ├── tool_registry.py    # Tool 등록/관리
│   │   └── memory.py           # 대화 기억 관리
│   │
│   ├── channels/               # 채널 어댑터 (메신저 연동)
│   │   ├── __init__.py
│   │   ├── base.py             # 채널 인터페이스 (추상 클래스)
│   │   ├── telegram.py         # 텔레그램 어댑터 ← MVP는 이것만
│   │   ├── discord.py          # (Phase 2)
│   │   └── kakaotalk.py        # (Phase 3)
│   │
│   ├── tools/                  # 개별 도구들
│   │   ├── __init__.py
│   │   ├── base.py             # Tool 인터페이스
│   │   ├── web_search.py       # 웹 검색
│   │   ├── weather.py          # 날씨 조회
│   │   ├── scheduler.py        # 스케줄러/크론
│   │   └── file_handler.py     # 파일 처리
│   │
│   ├── skills/                 # 스킬 (Tool 조합 패키지)
│   │   ├── __init__.py
│   │   ├── base.py             # Skill 인터페이스
│   │   ├── news_briefing.py    # 뉴스 브리핑 스킬
│   │   ├── schedule_manager.py # 일정 관리 스킬
│   │   └── code_review.py      # 코드 리뷰 스킬 (개발자 비서!)
│   │
│   └── prompts/                # 시스템 프롬프트 (md 파일)
│       ├── system.md           # SONAI 기본 성격/역할
│       ├── persona.md          # 페르소나 정의
│       └── user_context.md     # 사용자(성) 정보
│
├── tests/                      # 테스트
│   ├── test_agent.py
│   ├── test_tools.py
│   └── test_channels.py
│
└── docs/                       # 문서
    ├── SETUP.md                # 설치 가이드
    └── SKILLS_GUIDE.md         # 스킬 만드는 법
```

**성, 여기서 배울 점**:
- `prompts/` 폴더에 md 파일을 두는 구조 — OpenClaw의 SOUL.md, AGENTS.md와 같은 개념이다.
  코드를 안 건드리고 md 파일만 수정해서 Agent 성격을 바꿀 수 있다.
- `tools/base.py`에 Tool 인터페이스를 먼저 정의해놓으면,
  새 Tool을 만들 때 그 인터페이스만 구현하면 된다. (플러그인 패턴)

---

## 4. 핵심 모듈 설계

### 4.1 LLM Provider (모델 무관 설계)

```python
# sonai/core/llm_provider.py
# 이것이 "모델 무관" 설계의 핵심이다.
# Claude든 OpenAI든 이 인터페이스 뒤에 숨긴다.

from abc import ABC, abstractmethod

class LLMProvider(ABC):
    """LLM 제공자 추상 클래스"""
    
    @abstractmethod
    async def chat(self, messages: list, tools: list = None) -> dict:
        """메시지를 보내고 응답을 받는다"""
        pass
    
    @abstractmethod
    async def chat_with_tools(self, messages: list, tools: list) -> dict:
        """Tool Use를 포함한 대화"""
        pass


class ClaudeProvider(LLMProvider):
    """Anthropic Claude API 연동"""
    
    async def chat(self, messages, tools=None):
        # anthropic SDK 사용
        response = await self.client.messages.create(
            model="claude-sonnet-4-20250514",
            messages=messages,
            tools=tools or []
        )
        return self._parse_response(response)


class OpenAIProvider(LLMProvider):
    """OpenAI GPT API 연동"""
    
    async def chat(self, messages, tools=None):
        # openai SDK 사용
        response = await self.client.chat.completions.create(
            model="gpt-4o",
            messages=messages,
            tools=tools
        )
        return self._parse_response(response)
```

**성, 이럴 때 이 패턴을 써**: 
- Claude API 요금이 부담될 때 → config에서 OpenAI로 전환
- 특정 작업에 Claude가 더 잘할 때 → Tool별로 다른 모델 지정
- 새 모델(Gemini 등) 추가할 때 → Provider 하나만 구현

### 4.2 Tool 인터페이스

```python
# sonai/tools/base.py

class BaseTool(ABC):
    """모든 Tool의 부모 클래스"""
    
    name: str           # "get_weather"
    description: str    # "특정 도시의 현재 날씨를 조회한다"
    parameters: dict    # JSON Schema 형태의 파라미터 정의
    
    @abstractmethod
    async def execute(self, **kwargs) -> dict:
        """실제 실행 로직"""
        pass
    
    def to_claude_tool(self) -> dict:
        """Claude API Tool Use 형식으로 변환"""
        return {
            "name": self.name,
            "description": self.description,
            "input_schema": self.parameters
        }
    
    def to_openai_tool(self) -> dict:
        """OpenAI Function Calling 형식으로 변환"""
        return {
            "type": "function",
            "function": {
                "name": self.name,
                "description": self.description,
                "parameters": self.parameters
            }
        }
```

**성, 이거 핵심이야**: `to_claude_tool()`과 `to_openai_tool()`이 
같은 Tool을 각 LLM 형식에 맞게 변환해준다.
Tool은 한 번만 만들고, 어떤 LLM을 쓰든 그대로 동작한다.

### 4.3 Channel Adapter (채널 추상화)

```python
# sonai/channels/base.py

class BaseChannel(ABC):
    """메신저 채널 추상 클래스"""
    
    @abstractmethod
    async def start(self):
        """봇 시작"""
        pass
    
    @abstractmethod
    async def send_message(self, chat_id: str, text: str):
        """메시지 전송"""
        pass
    
    @abstractmethod
    async def on_message(self, handler):
        """메시지 수신 핸들러 등록"""
        pass
```

```python
# sonai/channels/telegram.py

class TelegramChannel(BaseChannel):
    """텔레그램 어댑터 — MVP는 이것만 구현"""
    
    async def start(self):
        # python-telegram-bot 라이브러리 사용
        self.app = Application.builder().token(TELEGRAM_TOKEN).build()
        self.app.add_handler(MessageHandler(filters.TEXT, self._handle))
        await self.app.run_polling()
    
    async def _handle(self, update, context):
        user_msg = update.message.text
        chat_id = update.effective_chat.id
        
        # Agent에게 전달
        response = await self.agent.process(user_msg, chat_id)
        
        # 응답 전송
        await self.send_message(chat_id, response)
```

**성, 여기서 배울 점**:
나중에 카카오톡을 추가할 때, `KakaoTalkChannel(BaseChannel)`을 만들고
`start()`, `send_message()`, `on_message()`만 구현하면 된다.
Agent 코드는 한 줄도 안 건드려. 이게 어댑터 패턴의 힘이야.

### 4.4 Agent Orchestrator (두뇌)

```python
# sonai/core/agent.py

class AgentOrchestrator:
    """SONAI의 두뇌 — 모든 판단이 여기서 일어난다"""
    
    def __init__(self, llm: LLMProvider, tools: ToolRegistry, memory: MemoryManager):
        self.llm = llm
        self.tools = tools
        self.memory = memory
    
    async def process(self, user_message: str, chat_id: str) -> str:
        # 1. 기억 불러오기
        context = await self.memory.get_context(chat_id)
        
        # 2. 시스템 프롬프트 + 사용자 컨텍스트 조합
        messages = self._build_messages(user_message, context)
        
        # 3. LLM에게 전달 (Tool 목록 포함)
        response = await self.llm.chat_with_tools(
            messages=messages,
            tools=self.tools.get_all_tools()
        )
        
        # 4. Tool 실행이 필요하면 실행 (Agent Loop)
        while response.has_tool_calls:
            tool_results = await self._execute_tools(response.tool_calls)
            response = await self.llm.chat_with_tools(
                messages=messages + tool_results,
                tools=self.tools.get_all_tools()
            )
        
        # 5. 기억 저장
        await self.memory.save(chat_id, user_message, response.text)
        
        return response.text
```

**성, 여기가 Agent의 핵심이야**:
4번 while 루프가 "Agent Loop"라고 불리는 것이다.
LLM이 "도구를 써야겠다"고 판단하면 도구를 실행하고,
그 결과를 다시 LLM에게 보여주고,
LLM이 "이제 답변할 수 있겠다" 할 때까지 반복한다.
이 루프가 단순 챗봇과 Agent의 결정적 차이다.

---

## 5. MVP 구현 순서 (Phase 1)

### Step 1: 프로젝트 셋업 (30분)
- Python 프로젝트 생성 (pyproject.toml, uv/poetry)
- .env 파일 (ANTHROPIC_API_KEY, TELEGRAM_BOT_TOKEN)
- 기본 디렉토리 구조 생성

### Step 2: LLM Provider (1시간)
- Claude Provider 구현 (기본 대화)
- OpenAI Provider 구현
- 설정으로 스위칭 가능하게

### Step 3: Telegram 연동 (1시간)
- 텔레그램 봇 생성 (@BotFather)
- TelegramChannel 어댑터 구현
- 메시지 수신 → LLM 응답 → 전송 파이프라인

### Step 4: Tool Use 기본 구조 (2시간)
- BaseTool 인터페이스
- ToolRegistry (도구 등록/조회)
- Agent Loop (도구 실행 루프)
- 첫 번째 Tool: get_current_time (간단한 것부터)

### Step 5: Memory (1시간)
- 대화 히스토리 저장 (SQLite)
- 컨텍스트 윈도우 관리 (최근 N개 대화)

### Step 6: 첫 번째 Skill (1시간)
- 뉴스 브리핑 또는 날씨 조회
- Tool 조합 + 프롬프트 패키징

### 🎯 MVP 완성 기준
텔레그램에서 SONAI에게 메시지를 보내면,
대화를 기억하고, 필요하면 도구를 써서, 똑똑하게 답변한다.

---

## 6. Phase 2-3 로드맵

### Phase 2: 기능 확장
- 추가 Tool: 웹 검색, 파일 처리, 코드 실행
- 추가 Skill: 일정 관리, 번역, 코드 리뷰
- 크론/스케줄러: 정기 브리핑
- MCP 프로토콜 도입 (외부 서비스 연동 표준화)

### Phase 3: 채널 확장
- Discord Adapter
- 카카오톡 Adapter (공식 오픈빌더 경유)
- 웹 UI (관리 대시보드)

---

## 7. Claude Code 작업 시 참고사항

이 설계서를 Claude Code 세션에 던져주고 이렇게 말하면 된다:

```
"이 SONAI 설계서를 기반으로 Step 1부터 구현을 시작해줘.
 Python 3.12, uv 패키지 매니저를 사용하고,
 먼저 프로젝트 구조를 잡아줘."
```

각 Step마다 테스트를 먼저 작성하고 구현하는 TDD 방식을 추천한다.
커밋 메시지는 기존 습관대로 "왜/무엇/결과" 형식으로.

---

*SONAI - 성의 첫 번째 AI 비서. 작게 시작하고, 빠르게 반복하자.*
