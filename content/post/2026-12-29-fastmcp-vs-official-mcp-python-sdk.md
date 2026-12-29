---
author: "Lionel.J"
title: "MCP 서버 구축 프레임워크 비교: FastMCP vs 공식 Python SDK"
subtitle: "두 파이썬 MCP 프레임워크의 데코레이터, 전송, 인증, 테스트를 비교하는 실무 가이드"
description: "PrefectHQ/fastmcp와 modelcontextprotocol/python-sdk를 데코레이터, 전송 방식, 인증, OpenAPI 마운트, 테스트 관점에서 비교해 적합한 MCP 서버 프레임워크를 선택하도록 돕습니다."
date: 2026-12-29T09:04:33+09:00
publishDate: 2026-12-29T09:04:33+09:00
lastmod: 2026-12-29T09:04:33+09:00
thumbnail: "/img/ai-skills/2026-12-29-fastmcp-vs-official-mcp-python-sdk/thumb.png"
image: ""
categories: ["AI"]
tags: ["AI", "MCP", "FastMCP", "Automation", "비교", "Agent"]
URL: "/2026/12/29/fastmcp-vs-official-mcp-python-sdk/"
draft: false
topic_key: "cmp:fastmcp-vs-official-mcp-python-sdk"
article_format: "comparison"
source_repos: ["PrefectHQ/fastmcp", "modelcontextprotocol/python-sdk"]
---

PrefectHQ/fastmcp와 modelcontextprotocol/python-sdk는 모두 파이썬 함수를 타입 힌트에서 생성된 스키마와 함께 MCP 도구, 리소스, 프롬프트로 노출할 수 있게 합니다. 공식 SDK는 프로토콜 참조 구현으로 OAuth를 갖춘 완전한 클라이언트를 제공하며, FastMCP는 같은 프로토콜 위에 클라이언트, 인터랙티브 Apps, CLI를 얹은 더 넓은 애플리케이션 프레임워크입니다. 결정적인 질문은 “어느 쪽이 더 많은 기능을 갖췄는가”가 아니라 “내 서버에 실제로 얼마나 많은 프레임워크 범위가 필요한가”입니다.

![MCP 서버 구축 프레임워크 비교: FastMCP vs 공식 Python SDK](/img/ai-skills/2026-12-29-fastmcp-vs-official-mcp-python-sdk/cover.png)

> FastMCP 1.0은 2024년 공식 MCP Python SDK에 통합되었습니다. 이후 독립형 FastMCP 프로젝트는 완전한 애플리케이션 프레임워크로 발전했고, 공식 SDK는 2.x 라인에 대한 호환성 계약을 유지하는 정식 프로토콜 구현으로 남아 있습니다.

## 1. 빠른 결론과 비교 매트릭스

| 항목 | PrefectHQ/fastmcp | modelcontextprotocol/python-sdk |
| --- | --- | --- |
| 범위 | 서버, 클라이언트, Apps, CLI, TS 포트 | 서버, 클라이언트, 확장, CLI |
| 데코레이터 API | `@mcp.tool` (괄호 없음) | `@mcp.tool()` (괄호 있음) |
| 전송 | stdio, Streamable HTTP, SSE | stdio, Streamable HTTP, SSE |
| 인증 | 인증 예제 + 미들웨어 | OAuth 클라이언트 + 서버 인가 |
| ASGI 마운트 | FastAPI/Starlette 통합 | ASGI 문서를 통한 FastAPI/Starlette |
| 테스트 | `tests/` + 클라이언트 헬퍼 | 인메모리 pytest 클라이언트 |
| 라이선스 / Python | Apache-2.0 / Python ≥3.11 | MIT / Python ≥3.11 |

가장 작은 의존성 범위, 엄격한 2.x API 호환성 계약, OAuth 토큰 획득·저장·갱신을 기본으로 처리하는 클라이언트를 원한다면 공식 SDK를 선택하세요. 해당 README에는 `mcp` 패키지가 프로토콜 참조 구현이며, 2026-07-28 프로토콜 버전과 이전 버전을 지원하고, Claude Agent SDK, Google ADK, OpenAI Agents SDK, FastMCP 자체에서 사용된다고 명시되어 있습니다.

대화 안에 렌더링되는 인터랙티브 Apps, 모든 서버를 조회하는 `fastmcp list`/`fastmcp call` CLI, TypeScript 대응 버전(`@prefecthq/fastmcp-ts`), MCP SDK v1과 v2 모두에서의 업그레이드 경로가 문서화된 올인원 애플리케이션 프레임워크를 원한다면 FastMCP를 선택하세요. 많은 팀이 둘을 함께 사용합니다. 프로토콜이 중요한 서버에는 공식 SDK를, 개발 속도가 우선하는 내부 도구에는 FastMCP를 쓰는 방식입니다.

## 2. 아키텍처와 런타임 실행 모델

![런타임 범위별 MCP 서버 프레임워크 선택](/img/ai-skills/2026-12-29-fastmcp-vs-official-mcp-python-sdk/diagram1.png)

*그림 1. 런타임 범위별 MCP 서버 프레임워크 선택*

두 프레임워크는 같은 핵심 루프를 공유합니다. 타입 힌트와 docstring이 있는 파이썬 함수가 MCP 도구가 되면, 프레임워크가 시그니처에서 JSON Schema를 생성하고, 인자를 검증하며, 프로토콜 요청을 디스패치합니다. 공식 SDK README는 이를 “JSON Schema 없음, 요청 파싱 없음, 검증 코드 없음, 프로토콜 처리 없음”이라고 분명히 밝히며, FastMCP README도 “스키마, 검증, 문서가 자동으로 생성됩니다”라는 동일한 주장을 합니다.

차이는 그 루프 위에 무엇이 올라가 있는지에 있습니다. FastMCP 저장소 구조에는 `fastmcp_slim/` 패키지, 별도의 `fastmcp_tasks/`, `fastmcp_events/`, `fastmcp_remote/` 모듈, `MIGRATION-PLAN-1.0.md`가 있는 `ts/` 디렉터리, `conformance/` 스위트가 있습니다. 단일 서버 기본 요소를 넘어 성장한 프레임워크임을 보여 주는 증거입니다. 공식 SDK의 `src/`에는 `mcp`와 `mcp-types` 패키지가 있으며, `schema/` 디렉터리에서 프로토콜 버전(`2025-11-25.json`, `2026-07-28.json`, `PINNED.json`)을 고정합니다. 이는 프로토콜 참조 구현이라는 역할을 반영합니다.

지침 파일도 다릅니다. 두 저장소 모두 AI 코딩 에이전트용 `AGENTS.md`와 `CLAUDE.md`를 제공하지만, FastMCP는 추가로 17개의 `SKILL.md` 파일을 제공합니다. 여기에는 에이전트에게 마이그레이션 대신 프로젝트의 기존 언어와 MCP 라이브러리를 사용하라고 명시하는 `skills/fastmcp-server/SKILL.md`와 `fastmcp list`, `fastmcp call`을 설명하는 `skills/fastmcp-client-cli/SKILL.md`가 포함됩니다. 공식 SDK는 테스트용 행위 문장 명명 규칙을 정의하는 `test-quality` 스킬을 포함해 3개의 `SKILL.md` 파일을 제공합니다.

실행 경계는 공식 SDK의 호환성 계약이 가장 중요해지는 지점입니다. 해당 `AGENTS.md`는 v2의 공개 API가 “2.x 라인을 위한 호환성 계약”이며, 제거, 이름 변경, 시그니처 변경은 유지관리자가 피해야 할 결정이라고 명시합니다. 반대로 FastMCP는 FastMCP 3, FastMCP 2, MCP SDK v1, MCP SDK v2, 저수준 SDK v1과 v2에서의 명시적 업그레이드 가이드를 제공합니다. API 범위가 더 빠르게 움직인다는 신호입니다.

## 3. 비용, 토큰 경제성과 과금 트레이드오프

두 프레임워크 모두 사용료를 받지 않으며 오픈 소스(Apache-2.0, MIT)입니다. 실제 비용 동인은 토큰 소비와 인프라이며, 두 저장소 모두 여기에 영향을 주는 메커니즘을 설명합니다.

공식 SDK README는 v2가 “v1보다 HTTP를 통한 도구 호출을 더 빠르게 처리한다”고 언급합니다. 이는 토큰 변화가 아니라 지연 시간과 처리량의 개선입니다. FastMCP의 `scripts/` 디렉터리에는 `benchmark_http_startup.py`와 `benchmark_imports.py`가 있어 프로젝트가 시작 비용과 임포트 비용을 일급 지표로 추적함을 보여 줍니다. 어느 저장소도 달러 수치를 공개하지 않으므로, 호출당 비용 주장은 사용하는 LLM 공급자에 따라 달라진다고 보세요.

| 비용 동인 | FastMCP 메커니즘 | 공식 SDK 메커니즘 | 최적화 레버 |
| --- | --- | --- | --- |
| 도구 스키마 토큰 | 타입 힌트에서 자동 생성 | 타입 힌트에서 자동 생성 | 시그니처 최소화 |
| 시작 / 임포트 시간 | `benchmark_imports.py`로 추적 | 저장소 내 벤치마크 없음 | 필요 시 `fastmcp_slim` 사용 |
| HTTP 도구 호출 지연 | Streamable HTTP 전송 | v2가 HTTP에서 v1보다 빠름 | Streamable HTTP 선호 |
| 클라이언트 인증 오버헤드 | 인증 예제 + 미들웨어 | OAuth 클라이언트가 토큰 캐시 | 클라이언트 세션 재사용 |
| 컨텍스트 팽창 | `llms.txt` / `llms-full.txt` 문서 | `i18n/` 문서, `docs_src/` | 전체 대신 `llms.txt` 제공 |
| 다중 서버 설정 | `mcp.json` MCPConfig | 서버별 클라이언트 설정 | `fastmcp list`로 일괄 처리 |

가장 실행 가능한 토큰 레버는 문서 소비입니다. FastMCP는 `llms.txt`(사이트맵)와 `llms-full.txt`(전체 문서)를 제공하며, README는 후자가 “LLM의 컨텍스트 창을 초과할 수 있다”고 경고합니다. 코딩 에이전트에 `llms.txt`를 시작점으로 제공하는 것이 문서화된 패턴입니다. 언어별로 772개 파일이 있는 공식 SDK의 `i18n/` 디렉터리도 비슷한 표면입니다. 트리 전체를 로드하지 말고 필요한 단일 언어 파일을 선택하세요.

## 4. 설정, MCP 통합과 실전 워크플로

### 시나리오 1: 공식 SDK로 최소 서버 만들기

```bash
uv add "mcp[cli]"      # or: pip install "mcp[cli]"
```

```python
from mcp.server import MCPServer

mcp = MCPServer("Demo")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers."""
    return a + b

@mcp.resource("greeting://{name}")
def greeting(name: str) -> str:
    """Greet someone by name."""
    return f"Hello, {name}!"
```

HTTP로 실행하고 MCP Inspector로 검사하세요:

```bash
uv run mcp dev server.py
uv run mcp run server.py --transport streamable-http
```

내부적으로 `mcp dev`는 서버를 대상으로 Inspector를 실행하고, `mcp run`은 전송을 시작합니다. `cli` 추가 기능은 `mcp dev`, `mcp run`, `mcp install`을 제공하므로 필요 없다면 기본 `mcp`만 설치하세요. 주의할 점은 `mcp` wheel이 `mcp-types`를 정확히 고정하므로 `uv add`가 루트 프로젝트의 런타임 의존성을 편집할 수 없다는 것입니다. 저장소의 `AGENTS.md`는 `pyproject.toml`의 `[tool.hatch.metadata.hooks.uv-dynamic-versioning].dependencies`에 요구 사항을 수동으로 추가한 뒤 `uv lock`을 실행하라고 안내합니다.

### 시나리오 2: CLI 탐색을 지원하는 FastMCP 서버

```bash
uv add fastmcp
```

```python
from fastmcp import FastMCP

mcp = FastMCP("Demo 🚀")

@mcp.tool
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

if __name__ == "__main__":
    mcp.run()
```

명령줄에서 모든 서버를 조회하세요:

```bash
fastmcp list http://localhost:8000/mcp
fastmcp list server.py --input-schema --output-schema
fastmcp list server.py --json
fastmcp list --command 'npx -y @modelcontextprotocol/server-github'
```

`fastmcp list`는 원격 URL, 로컬 파이썬 파일(`fastmcp run`으로 자동 실행), 여러 서버가 있는 `mcp.json` MCPConfig, 또는 stdio 명령을 받아들입니다. `--resources`와 `--prompt` 플래그는 리소스와 프롬프트를 포함하고, `--json`은 기계가 읽을 수 있는 출력을 생성합니다. 주의할 점은 데코레이터 문법이 다르다는 것입니다. FastMCP는 괄호 없이 `@mcp.tool`을 쓰고, 공식 SDK는 `@mcp.tool()`을 씁니다. 프레임워크 사이에서 복사·붙여넣기하면 조용히 깨집니다.

### 시나리오 3: 클라이언트 측 도구 호출

공식 SDK 클라이언트:

```python
import asyncio
from mcp import Client

async def main() -> None:
    async with Client("http://localhost:8000/mcp") as client:
        result = await client.call_tool("add", {"a": 1, "b": 2})
        print(result.structured_content)  # {'result': 3}

asyncio.run(main())
```

URL은 Streamable HTTP를 의미합니다. `Client`는 로컬 서버를 stdio 하위 프로세스로 실행하거나 사용자 지정 전송을 사용할 수도 있습니다. FastMCP의 클라이언트 축은 “로컬이든 원격이든, 프로그래밍 방식이든 CLI든 모든 MCP 서버”에 연결하며, `fastmcp-client-cli` 스킬은 CLI 경로를 MCP 서버를 워크플로에 통합하는 가장 빠른 방법으로 설명합니다.

## 5. 프로덕션 가드레일과 선택 플레이북

두 프레임워크 모두 프로덕션 배포를 지원하지만 강조점이 다릅니다. 공식 SDK README는 인가, OpenTelemetry 추적, 다중 워커 배포를 일급 기능으로 나열하고, “액세스 토큰을 대신 가져오고 저장하고 갱신하는” OAuth 클라이언트를 제공합니다. FastMCP README는 엔터프라이즈 거버넌스를 위해 별도의 Prefect 제품인 FastMCP Gateway를 가리킵니다. SSO, 도구 수준 RBAC, 감사 로그, 비공개 레지스트리를 제공하지만 이는 오픈 소스 프레임워크가 아닌 상용 계층입니다.

짚어 둘 보안 주의사항이 있습니다. 두 프레임워크 모두 기본적으로 도구 실행을 샌드박스하지 않으므로 파이썬 함수는 전체 프로세스 권한으로 실행됩니다. 공식 SDK의 `AGENTS.md`는 할당된 이슈에 연결되지 않은 풀 리퀘스트가 자동으로 닫힌다고 경고합니다. 이는 런타임이 아니라 거버넌스 신호입니다. FastMCP의 `conformance/` 디렉터리와 `advisories-panel.js`가 있는 `status-site/`는 활발한 적합성 및 권고 추적을 시사합니다.

| 팀 프로필 | 권장 사항 |
| --- | --- |
| 1인 개발자, 빠른 반복 | FastMCP — CLI, Apps, TS 포트 |
| 보안 엄격한 엔터프라이즈 | 공식 SDK — OAuth, OTel, 2.x 계약 |
| 하이브리드 멀티 에이전트 워크플로 | 둘 다 — 프로토콜은 SDK, 도구는 FastMCP |
| TypeScript 우선 팀 | FastMCP (`@prefecthq/fastmcp-ts`) |
| 최소 의존성 범위 | 공식 SDK (`mcp`만) |

## 자주 묻는 질문 (FAQ)

### FastMCP는 공식 SDK 내부의 FastMCP와 같은가요?

아니요. FastMCP 1.0은 2024년 공식 MCP Python SDK에 통합되었지만, 독립형 PrefectHQ/fastmcp 프로젝트는 이후 Apps, CLI, TypeScript 포트를 갖춘 완전한 애플리케이션 프레임워크로 독자적으로 발전했습니다. 공식 SDK의 `docs/` 디렉터리에는 아직 `fastmcp.md` 페이지가 남아 있어 과거 통합을 반영합니다.

### stdio만 쓰는 로컬 서버에는 어느 프레임워크를 써야 하나요?

어느 쪽이든 됩니다. 둘 다 stdio를 지원합니다. `cli` 추가 기능 없이 `mcp`만 필요하다면 공식 SDK가 더 작은 의존성입니다. FastMCP는 `npx -y @modelcontextprotocol/server-github` 같은 stdio 서버를 CLI에서 조회하는 `fastmcp list --command`를 추가합니다.

### 하위 프로세스를 띄우지 않고 MCP 서버를 테스트하려면 어떻게 하나요?

공식 SDK는 “하위 프로세스나 포트 없이” pytest에서 메모리 내로 서버를 호출하는 방법을 설명합니다. FastMCP는 `client/` 및 `conformance/` 스위트를 포함한 696개 파일의 `tests/` 디렉터리를 제공하며, 클라이언트 축이 프로그래밍 방식 연결을 지원합니다.

### FastMCP는 최신 프로토콜 버전을 지원하나요?

FastMCP는 MCP SDK v1과 v2에서의 업그레이드 가이드를 제공하며, `conformance/` 스위트로 프로토콜 적합성을 추적합니다. 공식 SDK는 `schema/` 디렉터리에 `2026-07-28.json`과 `2025-11-25.json`을 명시적으로 고정하고, v2가 2026-07-28 프로토콜 버전과 이전 버전을 지원한다고 밝힙니다.

### 기존 FastAPI 앱 안에 MCP 서버를 마운트할 수 있나요?

예. 공식 SDK는 ASGI 문서(`docs_src/asgi/`)를 통해 서버를 FastAPI 또는 Starlette 앱에 추가하는 방법을 설명합니다. FastMCP의 `examples/` 디렉터리에는 `apps/`와 `auth/` 예제가 있으며, README는 FastAPI/Starlette 통합을 프레임워크 범위의 일부로 설명합니다.

### 두 프레임워크가 요구하는 Python 버전은 무엇인가요?

둘 다 Python 3.11 이상이 필요합니다. FastMCP의 `CLAUDE.md`는 “Python ≥3.11”이라고 밝히고, 공식 SDK의 README는 Requirements 아래에 “Python 3.11+”를 나열합니다.

실무적 결론은 이렇습니다. 프로토콜 충실도와 안정적인 2.x 계약이 가장 중요하다면 공식 SDK로 시작하고, CLI 탐색, 인터랙티브 Apps, TypeScript 대응 버전을 원한다면 FastMCP를 선택하세요. 많은 프로덕션 팀이 외부 공개 서버에는 공식 SDK를, 내부 도구에는 FastMCP를 표준으로 삼습니다.

출처: https://github.com/PrefectHQ/fastmcp, https://github.com/modelcontextprotocol/python-sdk
