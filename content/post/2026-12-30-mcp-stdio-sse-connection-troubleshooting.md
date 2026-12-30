---
author: "Lionel.J"
title: "MCP 서버 연결 오류 진단: stdio, Streamable HTTP, SSE 점검 가이드"
subtitle: "전송·프로세스·스트림 경계를 먼저 분리하고 MCP Inspector로 수정 사항을 검증하세요."
description: "MCP 서버 연결 오류의 주요 원인을 진단합니다. stdio JSON-RPC 스트림 깨짐, GUI 클라이언트의 PATH와 venv 해석 문제, Streamable HTTP 또는 SSE 연결 실패를 점검합니다."
date: 2026-12-30T09:04:33+09:00
publishDate: 2026-12-30T09:04:33+09:00
lastmod: 2026-12-30T09:04:33+09:00
thumbnail: "/img/ai-skills/2026-12-30-mcp-stdio-sse-connection-troubleshooting/thumb.png"
image: ""
categories: ["AI"]
tags: ["AI", "MCP", "Claude Code", "Cursor", "트러블슈팅", "Skill"]
URL: "/2026/12/30/mcp-stdio-sse-connection-troubleshooting/"
draft: false
topic_key: "recipe:mcp-stdio-sse-connection-troubleshooting"
article_format: "troubleshooting"
source_repos: ["modelcontextprotocol/inspector", "modelcontextprotocol/servers"]
---

대부분의 MCP 연결 오류는 프로토콜 버그가 아니라 경계(boundary) 문제입니다. 클라이언트가 셸과 비슷한 환경에서 stdio 서버를 실행하지 못하거나, stdout에 다른 내용을 써서 JSON-RPC 스트림을 망가뜨리거나, 시작된 적 없는 HTTP 엔드포인트 또는 여전히 사용 중단된 HTTP+SSE 전송을 사용하는 엔드포인트를 가리키는 경우입니다. 이 체크리스트는 그러한 사례를 분리하고, 각 증상을 검증 명령에 매핑하며, Web·CLI·TUI·`mcpdo` 인터페이스를 갖춘 단일 패키지인 MCP Inspector로 수정 사항을 확인해 프로덕션 구성을 건드리기 전에 검증합니다.

![MCP 서버 연결 오류 진단: stdio, Streamable HTTP, SSE 점검 가이드](/img/ai-skills/2026-12-30-mcp-stdio-sse-connection-troubleshooting/cover.png)

> 아키텍처 핵심: 구성을 수정하기 전에 네 경계 중 하나를 분리하세요. 전송(stdio 대 Streamable HTTP), 프로세스 실행(PATH, Node 엔진, Python 인터프리터), 스트림 규율(stdout은 JSON-RPC 전용), Inspector 자체의 웹 계층(TLS와 `ALLOWED_ORIGINS`)입니다. 모든 계층을 한 번에 다시 쓰지 말고 증상과 맞는 경계를 수정하세요.

## 1. 증상 진단 매트릭스: 문제가 발생하는 이유

| 증상 / 오류 패턴 | 근본 원인 | 빠른 검증 명령 | 주요 수정 |
| --- | --- | --- | --- |
| stdio 연결 후 응답 없음 | 하위 프로세스가 stdin을 기다리고 포트 없음 | `uvx mcp-server-git` 단독 실행 | 클라이언트나 Inspector가 실행하게 함 |
| 깨진 출력 또는 비-JSON 출력 | stdout은 JSON-RPC 채널, 로그가 프레이밍을 깨뜨림 | 서버 단독 실행 후 출력 줄 수 확인 | stdout은 프로토콜 전용으로 유지 |
| 명령을 찾지 못하고 즉시 종료 | 클라이언트 PATH에 Node나 `npx` 없음 | 클라이언트 환경에서 `node -v` | 절대 경로 사용, Windows는 `cmd /c npx` |
| Python 서버 모듈 오류 | 클라이언트가 venv를 상속하지 않음 | `python -m mcp_server_git` | `uvx mcp-server-git`로 전환 |
| URL 거부 또는 스트림 단절 | 서버 미시작 또는 레거시 SSE 엔드포인트 | `server-everything streamableHttp` 시작 | `--transport streamable-http` 사용 |
| 업그레이드 후 알 수 없는 플래그 | v1 플래그와 v2 `--config`/`--catalog` 불일치 | `mcpdo --help` | 플래그 이전 또는 `@v1-latest` 고정 |

MCP servers README는 이 구분을 정확히 정의합니다. stdio에서는 클라이언트가 서버를 하위 프로세스로 실행하고 그 프로세스의 stdin과 stdout으로 통신하며, 서버는 포트를 열지 않습니다. Streamable HTTP에서는 서버가 HTTP 서비스로 독립 실행되며 여러 클라이언트에 서비스할 수 있습니다. `src/`의 모든 참조 서버는 기본적으로 stdio를 제공하고, Everything은 `streamableHttp` 인자로, 나머지는 `--transport streamable-http`로 `http://127.0.0.1:3001/mcp`에서 Streamable HTTP도 제공할 수 있으며 이 주소는 `PORT`와 `HOST`로 변경합니다. 이 비대칭성이 누가 실패를 소유하는지 결정합니다. stdio 오류는 클라이언트 프로세스 환경 내부의 실행 또는 스트림 오류이고, HTTP 오류는 그 외부의 도달 가능성 또는 전송 오류입니다.

프로세스 경계는 대부분의 GUI 클라이언트 실패가 시작되는 곳입니다. 하위 프로세스를 띄우는 것은 터미널이 아니라 클라이언트이기 때문입니다. PATH, 설치된 Node 빌드, 활성화된 Python 가상 환경은 모두 클라이언트 환경에 속합니다. Inspector 자체는 Node `^22.23.4 || ^24.22.1 || >=26.12.1`(지원되는 각 버전 계열의 패치 릴리스)을 요구하며, servers README는 Windows에서 `npx`를 `command: "cmd"`로 감싸고 `args`를 `"/c", "npx"`로 시작해야 한다고 덧붙입니다. 스트림 경계도 마찬가지로 중요합니다. stdout이 프로토콜 채널이므로 README는 정상 동작하는 stdio 서버가 “최대 한 줄의 시작 알림”을 출력한 뒤 stdin을 기다리며 멈춘 것처럼 보인다고 설명합니다. 그보다 수다스러운 출력은 프레이밍 깨짐 후보입니다.

## 2. 장애와 복구 루프의 구조

![stdio와 HTTP 전송별 MCP 연결 장애 분류](/img/ai-skills/2026-12-30-mcp-stdio-sse-connection-troubleshooting/diagram1.png)

*그림 1. stdio와 HTTP 전송별 MCP 연결 장애 분류*

다른 무엇을 디버깅하기 전에 먼저 버전 계열을 고정하세요. v2는 `v2/main`에서 개발되어 `main`에 병합되고 npm `latest` 태그로 게시됩니다. 레거시 v1 계열은 `v1/main`에 존재하며 보안 수정만 받고 `v1-latest`(`npx @modelcontextprotocol/inspector@v1-latest`)로 게시됩니다. `docs/v1-to-v2-migration.md`의 마이그레이션 가이드는 변경 사항을 열거합니다. CLI 플래그, `--config` 대 `--catalog` 분리, Node 엔진 상향, 환경변수 이름 변경 등이므로 "unknown option" 실패는 서버 고장보다 버전 불일치인 경우가 거의 항상입니다.

stdio 분기는 프로세스가 아예 시작되는지에 따라 갈립니다. Inspector는 명령(`npx @modelcontextprotocol/inspector uvx mcp-server-git`)을 넘기면 stdio 서버를 대신 실행해 주므로, 실행 실패와 프로토콜 실패를 가장 빠르게 구분할 수 있습니다. 프로세스가 전혀 시작되지 않으면 인터프리터 해석을 살펴보세요. README는 Python 서버에 `uvx`를 권장하고, 다른 방법으로 `pip install mcp-server-git` 후 `python -m mcp_server_git`를 제시합니다. 클라이언트가 셸을 상속하지 않을 때 이 두 경로는 매우 다르게 해석됩니다.

HTTP 분기는 도달 가능성과 전송 세대에 따라 갈립니다. 먼저 서버를 시작한 뒤(`npx @modelcontextprotocol/server-everything streamableHttp`) URL에 연결하세요. `mcpdo connect https://example.com/mcp`는 임시 HTTP/SSE 연결을 처리하고, `mcpdo servers/list`와 `mcpdo connect entry-name`은 카탈로그 항목을 다룹니다. 반복 가능한 검사를 위해 CLI 인터페이스(`--cli`)는 `--format json`, `jq`, 종료 코드 맵(`docs/cli-smoke-testing.md`)을 기반으로 connect → list → call → assert 워크플로를 문서화합니다. 여기에는 두 가지 측면 경계도 속합니다. 시크릿 — OAuth 토큰, OAuth 클라이언트 시크릿, stdio `env:` 값은 가능하면 OS 키체인에 저장되고, 그렇지 않으면 키를 제공하지 않는 한 `~/.mcp-inspector/secrets.json`에 암호화 없이 저장됩니다(`docs/secret-storage.md`) — 그리고 Inspector 자체의 HTTPS 계층은 `INSPECTOR_TLS_KEY_PATH`, `INSPECTOR_TLS_CERT_PATH`, `ALLOWED_ORIGINS`, 그리고 아웃바운드 프라이빗 CA 서버용 `NODE_EXTRA_CA_CERTS`로 제어됩니다(`docs/tls.md`).

## 3. 단계별 수정과 구성 레시피

### 수정 1: stdio 서버가 멈추거나 프로토콜 외 출력을 내보낼 때

**증상:** 클라이언트가 서버가 실행되었다고 보고하지만 도구가 나타나지 않거나, 서버 출력에 JSON-RPC가 아닌 줄이 포함됩니다.

**정확한 명령:**

```bash
# stdio 서버: Inspector가 실행합니다
npx @modelcontextprotocol/inspector uvx mcp-server-git

# 같은 패키지의 다른 인터페이스
npx @modelcontextprotocol/inspector --cli
npx @modelcontextprotocol/inspector --tui
```

```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    }
  }
}
```

**동작 방식:** stdio에서는 클라이언트가 프로세스를 실행하고 stdin/stdout으로 JSON-RPC를 주고받으므로 포트가 바인딩되지 않고 서버 수명은 클라이언트 수명과 같습니다. 위 Inspector 명령은 그 실행을 대신 수행하므로, 클라이언트가 적용할 조건을 정확히 재현합니다.

**검증 확인:** 터미널에서 서버 자체 시작 명령 — `uvx mcp-server-git` — 을 실행하고, 최대 한 줄의 시작 알림을 출력한 뒤 유휴 상태로 있는지 확인하세요. README는 이것이 예상 동작이라고 설명합니다. 프로세스는 stdin의 메시지를 기다리고 있습니다.

**주의점:** stdout에 추가로 쓰는 모든 줄은 프로토콜 프레이밍과 경쟁하므로 진단 출력은 다른 곳으로 보내세요. 또한 Inspector는 stdio `env:` 값을 관리형 시크릿으로 취급하므로, 서버가 시작되지만 인증에 실패하는 경우 다른 저장소를 읽고 있을 수 있습니다. 데스크톱에서는 OS 키체인, libsecret이나 Secret Service가 없는 헤드리스·SSH·Termux·컨테이너 세션에서는 `~/.mcp-inspector/secrets.json`입니다.

### 수정 2: GUI 클라이언트에서 npx, node, Python 인터프리터를 찾지 못할 때

**증상:** 서버가 명령을 찾지 못함 또는 import 오류로 즉시 종료되지만, 동일한 구성이 셸에서는 작동합니다.

**정확한 명령과 구성:**

```bash
uvx mcp-server-git          # Python 서버에 권장
pip install mcp-server-git  # 다른 방법
python -m mcp_server_git
```

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/files"]
    },
    "git": {
      "command": "uvx",
      "args": ["mcp-server-git", "--repository", "path/to/git/repo"]
    },
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    }
  }
}
```

Windows에서는 `npx` 항목을 감싸고 `uvx` 항목은 그대로 둡니다.

```json
{
  "mcpServers": {
    "memory": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-memory"]
    }
  }
}
```

**동작 방식:** 클라이언트는 자체 환경으로 하위 프로세스를 실행하므로 절대 경로와 `uvx` 같은 자체 완결형 러너를 사용하면 셸 프로필 의존성을 제거할 수 있습니다. Windows의 `cmd /c` 래퍼는 그곳에서 `npx`가 셸 셰임으로 해석되기 때문에 필요합니다.

**검증 확인:** `node -v`가 `^22.23.4 || ^24.22.1 || >=26.12.1`을 충족하는지 확인하고, 구성된 정확한 명령을 실행하며, `npx -p @modelcontextprotocol/inspector mcpdo --help`로 Inspector 패키지 자체가 해당 환경에서 해석되는지 확인하세요.

**주의점:** v2는 Node 엔진 하한을 올리고 환경변수 이름을 바꿨으므로 v1을 충족하던 머신이 v2에서 조용히 실패할 수 있습니다. 업그레이드 전에 `docs/v1-to-v2-migration.md`를 읽으세요. 별도로, 잘 알려진 여러 서버(PostgreSQL, SQLite, GitHub, Slack, Puppeteer, Redis, Sentry 등)는 `servers-archived` 저장소로 아카이브되었으므로, 더 이상 해석되지 않는 패키지는 PATH 버그가 아니라 유지보수 신호입니다. 여기서 선별된 세트는 `src/` 아래의 서버 7개 — npm의 TypeScript 패키지 4개, PyPI의 Python 패키지 3개 — 입니다.

### 수정 3: HTTP/SSE 연결이 실패·단절되거나 원본 계층에서 거부될 때

**증상:** URL 연결이 거부되거나 끊기거나, HTTPS를 통한 Inspector 웹 UI가 호스트 또는 아웃바운드 TLS 핸드셰이크를 거부합니다.

**정확한 명령:**

```bash
# Streamable HTTP 서버: 먼저 시작한 뒤 URL에 연결
npx @modelcontextprotocol/server-everything streamableHttp
# 기본 바인드: http://127.0.0.1:3001/mcp (PORT와 HOST로 변경)

npx -p @modelcontextprotocol/inspector mcpdo --help
mcpdo servers/list
mcpdo connect entry-name
mcpdo connect https://example.com/mcp
```

**동작 방식:** HTTP 전송은 서버 수명을 클라이언트 수명과 분리하므로 도달 가능성은 구성의 부작용이 아니라 전제 조건입니다. Everything은 `streamableHttp` 인자로 Streamable HTTP를 노출하며, README는 사용 중단된 HTTP+SSE 전송도 다룹니다. 다른 참조 서버들은 `--transport streamable-http`를 사용합니다. HTTP+SSE는 사용 중단되었으므로 장시간 유지되는 SSE 스트림이 끊기는 것은 전송 세대 문제이며, 유지되는 경로는 Streamable HTTP입니다.

**검증 확인:** 서버를 시작하고 Inspector에서 `http://127.0.0.1:3001/mcp`에 연결한 뒤, `PORT`/`HOST`를 바꿔 반복하고 새 URL에 연결하세요. 자동화에는 `--cli` 인터페이스와 `--format json`을 사용해 `jq`로 파이프하고, 문서화된 종료 코드 맵에 대해 검증하세요. OAuth는 `docs/cli-smoke-testing.md`에 설명된 대로 비대화형으로 유지하세요.

**주의점:** Inspector의 Web 인터페이스는 Vite + React + Mantine 단일 페이지 앱과 Node 백엔드(`clients/web`: `src/`는 브라우저 앱, `server/`는 Node 백엔드)로 구성되므로 브라우저가 MCP 서버와 직접 MCP를 주고받지 않습니다. 따라서 브라우저 origin 불만은 보통 Inspector 자체의 HTTPS 설정 — `docs/tls.md`의 사용자 지정 호스트명과 `ALLOWED_ORIGINS` — 에 속하며, 프라이빗 CA 서버에 대한 아웃바운드 신뢰는 `NODE_EXTRA_CA_CERTS`로 구성됩니다. 또한 v2는 `--config`와 `--catalog`를 분리하므로, "사라진" 연결은 단순히 잘못된 파일에 기록된 것일 수 있습니다.

## 4. 검증 체크리스트와 예방 가드레일

- **stdio 스모크 검사:** `npx @modelcontextprotocol/inspector uvx mcp-server-git`가 예상한 도구를 반환합니다. `uvx mcp-server-git`를 단독 실행하면 시작 알림이 최대 한 줄만 출력됩니다.
- **HTTP 스모크 검사:** `npx @modelcontextprotocol/server-everything streamableHttp`를 시작하고 `http://127.0.0.1:3001/mcp`에 연결한 뒤, `PORT` 또는 `HOST`를 변경한 후 다시 검증합니다.
- **CI 검사:** `--cli`를 `--format json`과 함께 구동하고 `jq`로 파이프한 뒤 문서화된 종료 코드에 따라 분기합니다. OAuth 흐름은 비대화형으로 유지합니다.
- **연결 CLI 검사:** `mcpdo servers/list`가 예상한 카탈로그 항목을 보여 주고, `mcpdo connect entry-name`이 성공한 뒤 스크립트에서 사용합니다.
- **버전 정책:** `latest`의 v2를 추적하고, 마이그레이션할 수 없는 환경에는 `@v1-latest`를 남겨 두되 v1은 보안 수정만 받는다는 점을 이해합니다.
- **환경 위생:** 프로젝트 도구에서 Node 엔진 하한을 강제하고, 공유 Windows 템플릿에 `cmd /c npx` 래퍼를 포함하며, venv 의존 `python -m` 호출보다 `uvx`를 선호합니다.
- **구성 위생:** stdout을 프로토콜 전용으로 유지하고, 시크릿을 키체인(또는 암호화된 `secrets.json`, 영속화가 허용되지 않는 곳에서는 메모리 전용)에 저장하며, `ALLOWED_ORIGINS`를 좁게 유지하고, 프로덕션 엔드포인트 대신 `test-servers/`의 조합 가능한 서버로 테스트합니다.
- **게이트 설계:** Inspector 자체 품질 게이트는 `validate`, `coverage`, `smoke`, `verify:*` 스크립트를 CI와 로컬 실행 사이에서 분리합니다(`docs/quality-gate.md`). 이는 자체 MCP 서버 저장소에 쓸 수 있는 실용적인 템플릿입니다.

## 5. 트레이드오프와 접근 방식을 바꿀 시점

각 완화책은 한 가지 속성을 얻는 대신 다른 비용을 치릅니다. `uvx`는 venv 결합을 제거하지만 네트워크에 의존하는 러너 단계를 추가합니다. 절대 경로는 해석 문제를 해결하지만 구성을 머신별로 만듭니다. 키체인 저장은 기본값이지만 libsecret이나 Secret Service가 없는 Linux에서는 사용할 수 없고, 볼륨이 마운트된 컨테이너는 파일로 폴백합니다. 무엇보다 servers 저장소는 자체 서버가 교육용 참조 구현이며 "프로덕션 준비 솔루션이 아니다"라고 명시적으로 경고하므로, 연결 테스트가 초록색이라고 해서 프로덕션 보장이 아니라 자체 위협 모델의 출발점일 뿐입니다.

| 상황 | 선호 | 이유 | 주의 |
| --- | --- | --- | --- |
| 로컬 클라이언트 하나, 포트 없음 | stdio | 클라이언트가 프로세스 수명 소유 | 클라이언트 내부 PATH와 엔진 |
| 다수 클라이언트 또는 원격 접근 | Streamable HTTP | 독립 서비스, 다수 클라이언트 지원 | 먼저 시작, `PORT`/`HOST`, TLS |
| 기존 SSE 전용 엔드포인트 | Streamable HTTP | HTTP+SSE는 사용 중단으로 문서화 | `mcpdo`는 HTTP/SSE URL도 연결 |
| 스크립트 CI 검증 | `--cli` + `--format json` | 결정적 종료 코드 맵 | OAuth 비대화형 유지 |
| 반복되는 명명된 명령 | `mcpdo` | 한 번 연결 후 로컬 데몬으로 재사용 | 실험적 인터페이스 |
| 구 플래그에서 이전 불가 | `@v1-latest` | v1은 보안 수정만 제공 | 고정된 플래그, 향후 마이그레이션 |

## 자주 묻는 질문 (FAQ)

### 터미널에서 stdio 서버를 실행하면 왜 멈춘 것처럼 보이나요?

예상된 동작입니다. stdio 서버는 포트를 열지 않고 최대 한 줄의 시작 알림을 출력한 뒤 stdin의 메시지를 기다립니다. 직접 실행하지 말고, 명령을 클라이언트나 `npx @modelcontextprotocol/inspector uvx mcp-server-git`에 넘겨 실행하게 한 뒤 도구를 살펴보세요.

### Inspector가 내 컴퓨터에서 즉시 실패하는 이유는 무엇인가요?

먼저 Node 빌드를 확인하세요. Inspector는 `^22.23.4 || ^24.22.1 || >=26.12.1`, 특히 지원되는 각 버전 계열의 패치 릴리스를 요구하며, v2는 v1 대비 해당 엔진 요구사항을 명시적으로 올렸습니다. v1 시절 플래그나 환경변수도 함께 쓰고 있다면 다른 무엇을 바꾸기 전에 `docs/v1-to-v2-migration.md`를 읽으세요.

### Inspector를 위해 MCP 서버에 CORS를 구성해야 하나요?

보통은 아닙니다. Web 인터페이스는 브라우저 앱과 Node 백엔드로 구성되며 백엔드가 MCP 연결을 수행하므로, 브라우저가 MCP 전송 구간이 아닙니다. Origin 게이팅은 Inspector 자체의 HTTPS 배포에 속하며, 사용자 지정 호스트명은 `ALLOWED_ORIGINS`로 처리하고 프라이빗 CA 엔드포인트에 대한 아웃바운드 신뢰는 `NODE_EXTRA_CA_CERTS`를 사용합니다. 둘 다 `docs/tls.md`에 문서화되어 있습니다.

### 지금은 SSE와 Streamable HTTP 중 무엇을 써야 하나요?

Streamable HTTP를 사용하세요. Everything은 `streamableHttp`로, 다른 참조 서버들은 `--transport streamable-http`로 이를 노출하며, README는 HTTP+SSE를 호환성을 위해 남겨 둔 사용 중단 전송으로 취급합니다. 기존 HTTP/SSE URL에 임시로 연결해야 한다면 `mcpdo connect https://example.com/mcp`가 그 연결 CLI 경로입니다.

### 패키지가 더 이상 해석되지 않는데, 서버가 아카이브된 건가요?

가능성이 있습니다. PostgreSQL, SQLite, GitHub, Slack, Puppeteer, Redis, Sentry 및 여러 서버가 이제 `servers-archived` 저장소에 있으며, Brave Search는 공식 서버로 대체되었습니다. 여기서 유지되는 세트는 의도적으로 작습니다 — `src/` 아래 서버 7개 — 그리고 README는 더 넓은 커뮤니티 서버를 탐색하려면 MCP Registry를 가리킵니다.

### 브라우저를 열지 않고 수정 사항을 검증하려면 어떻게 하나요?

스크립트 가능한 인터페이스를 사용하세요. `npx @modelcontextprotocol/inspector --cli`는 `--format json`, `jq`, 문서화된 종료 코드 맵을 사용해 connect → list → call → assert 워크플로를 지원하며, `mcpdo servers/list`는 패키지가 볼 수 있는 카탈로그 항목을 확인해 줍니다. 무인 실행이 가능하도록 OAuth 흐름은 비대화형으로 유지하세요.

두 가지 핵심: 구성을 보기 전에 경계를 진단하세요 — 전송, 프로세스 실행, stdout 규율, Inspector 자체 웹 계층 — 그리고 모든 수정 사항을 클라이언트도 실행할 수 있는 명령으로 확인하세요. 지원하는 버전 계열을 고정하고, stdout을 프로토콜 전용으로 유지하며, Inspector가 stdio 서버를 실행하게 하고 HTTP 서버는 직접 시작하세요.

출처: https://github.com/modelcontextprotocol/inspector, https://github.com/modelcontextprotocol/servers
