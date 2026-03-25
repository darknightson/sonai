# SONAI - Claude Code 프로젝트 규칙서

## 프로젝트 개요
- **프로젝트명**: SONAI (개인 AI 비서)
- **기술 스택**: Python 3.12 + FastAPI + Telegram Bot + Claude/OpenAI API
- **패키지 매니저**: uv
- **레포**: https://github.com/darknightson/sonai

## 언어 규칙
- 코드: 영어 (변수명, 함수명, 클래스명, 주석)
- 커밋 메시지: 한국어
- 문서 (README, docs): 한국어
- docstring: 한국어

---

## Git 커밋 컨벤션

### 커밋 메시지 형식
```
<type>: <제목>

- 왜: <이 변경이 필요한 이유>
- 무엇: <구체적으로 변경한 내용>
- 결과: <이 변경으로 달라지는 것>
```

### Type 종류
| Type | 용도 |
|------|------|
| feat | 새 기능 추가 |
| fix | 버그 수정 |
| docs | 문서 변경 |
| refactor | 리팩토링 (기능 변경 없음) |
| test | 테스트 추가/수정 |
| chore | 빌드, 설정, 의존성 변경 |
| style | 코드 포맷팅 (동작 변경 없음) |

### 커밋 메시지 예시
```
feat: 텔레그램 채널 어댑터 구현

- 왜: MVP의 메인 인터페이스로 텔레그램 봇이 필요
- 무엇: TelegramChannel 클래스 구현, 메시지 수신/발신 핸들러 추가
- 결과: 텔레그램에서 SONAI와 대화 가능
```

### 커밋 규칙
- 하나의 커밋은 하나의 논리적 변경만 포함
- 커밋 전 반드시 테스트 통과 확인
- WIP 커밋 금지 (작업 중인 코드는 커밋하지 않음)

---

## 브랜치 전략

### 브랜치 구조
```
main          ← 배포 가능한 안정 코드
└── develop   ← 개발 통합 브랜치
    ├── feat/telegram-adapter    ← 기능 브랜치
    ├── feat/llm-provider        ← 기능 브랜치
    └── fix/memory-leak          ← 버그 수정 브랜치
```

### 브랜치 네이밍
- 기능: `feat/<기능명>` (예: `feat/telegram-adapter`)
- 버그: `fix/<버그명>` (예: `fix/memory-leak`)
- 문서: `docs/<문서명>` (예: `docs/setup-guide`)
- 리팩토링: `refactor/<대상>` (예: `refactor/agent-loop`)

### 작업 흐름
1. develop에서 기능 브랜치 생성
2. 기능 브랜치에서 작업 및 커밋
3. PR 생성 (develop ← feat/xxx)
4. develop에 머지
5. 안정 확인 후 main에 머지

---

## PR (Pull Request) 컨벤션

### PR 제목 형식
```
[<type>] <기능 설명>
```

### PR 본문 템플릿
```
## 변경 사항
- 왜: <이 PR이 필요한 이유>
- 무엇: <변경 내용 요약>

## 상세 내용
- <구체적인 변경 사항 1>
- <구체적인 변경 사항 2>

## 테스트
- [ ] 단위 테스트 통과
- [ ] 수동 테스트 완료

## 관련 이슈
- closes #이슈번호 (있을 경우)
```

---

## 코딩 스타일

### Python
- Python 3.12 기준
- 타입 힌트 필수 (모든 함수 파라미터, 반환값)
- async/await 우선 (비동기 코드 기본)
- docstring: Google 스타일, 한국어
- 포매터: ruff format
- 린터: ruff check
- 줄 길이: 120자

### 함수/클래스 네이밍
```python
# 클래스: PascalCase
class TelegramChannel:

# 함수/메서드: snake_case
async def send_message():

# 상수: UPPER_SNAKE_CASE
MAX_RETRY_COUNT = 3

# private: 언더스코어 접두사
def _parse_response():
```

### 파일 구조 규칙
- 하나의 파일에 하나의 주요 클래스
- 파일명은 클래스명의 snake_case (예: `telegram_channel.py`)
- `__init__.py`에서 public API만 export

### import 순서
```python
# 1. 표준 라이브러리
import os
from datetime import datetime

# 2. 서드파티 라이브러리
from fastapi import FastAPI
from anthropic import Anthropic

# 3. 로컬 모듈
from sonai.core.agent import AgentOrchestrator
```

---

## 테스트 규칙
- 테스트 프레임워크: pytest + pytest-asyncio
- 테스트 파일: `tests/test_<모듈명>.py`
- 새 기능은 반드시 테스트와 함께 커밋
- 테스트 함수명: `test_<행동>_<조건>_<기대결과>`

```python
# 예시
async def test_send_message_with_valid_input_returns_success():
    ...

async def test_agent_process_when_tool_needed_executes_tool():
    ...
```

---

## 디렉토리 구조
```
sonai/
├── CLAUDE.md              ← 이 파일 (Claude Code 규칙서)
├── README.md
├── pyproject.toml
├── .env.example
├── .gitignore
│
├── sonai/                 ← 메인 패키지
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── core/              ← 핵심 엔진
│   ├── channels/          ← 채널 어댑터
│   ├── tools/             ← 도구
│   ├── skills/            ← 스킬
│   └── prompts/           ← 시스템 프롬프트 (md 파일)
│
├── tests/                 ← 테스트
├── docs/                  ← 문서
│   └── SONAI_ARCHITECTURE.md
└── scripts/               ← 유틸리티 스크립트
```

---

## 환경 변수
- `.env` 파일은 절대 커밋하지 않음
- `.env.example`에 필요한 키 목록만 관리
- 필수 키: ANTHROPIC_API_KEY, OPENAI_API_KEY, TELEGRAM_BOT_TOKEN

---

## Claude Code 작업 지침

### 코드 작성 시
1. 설계서(`docs/SONAI_ARCHITECTURE.md`) 참조
2. 기존 코드 패턴과 일관성 유지
3. 타입 힌트 + docstring 필수
4. 에러 핸들링은 구체적으로 (bare except 금지)

### 커밋 시
1. 변경 사항을 논리적 단위로 분리
2. "왜/무엇/결과" 형식의 커밋 메시지 작성
3. 커밋 전 ruff check + pytest 실행

### PR 생성 시
1. PR 템플릿에 맞춰 작성
2. 변경 사항 요약 + 테스트 결과 포함
3. develop 브랜치 대상으로 생성

### 코드 리뷰 요청 시
1. 변경 파일 목록과 의도 설명
2. 우려 사항이나 트레이드오프 명시
