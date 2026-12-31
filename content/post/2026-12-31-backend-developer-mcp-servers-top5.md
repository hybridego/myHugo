---
author: "Lionel.J"
title: "백엔드 MCP 서버 스택: PR·SQL·브라우저 QA용 5개 서버 추천"
subtitle: "검증된 설정 스니펫과 명시적 쓰기 경계, 토큰 예산 제어를 담은 5개 서버 스택"
description: "GitHub, PostgreSQL용 MCP Toolbox, Playwright, 참조 Filesystem·Git 서버, FastMCP 가드레일을 조합해 백엔드 MCP 스택을 구성하는 방법과 쓰기 경계, 토큰 예산을 설명합니다."
date: 2026-12-31T09:04:33+09:00
publishDate: 2026-12-31T09:04:33+09:00
lastmod: 2026-12-31T09:04:33+09:00
thumbnail: "/img/ai-skills/2026-12-31-backend-developer-mcp-servers-top5/thumb.png"
image: ""
categories: ["AI"]
tags: ["AI", "Agent", "MCP", "Automation", "Docker", "Claude Code"]
URL: "/2026/12/31/backend-developer-mcp-servers-top5/"
draft: false
topic_key: "roundup:backend-developer-mcp-servers-top5"
article_format: "roundup"
source_repos: ["github/github-mcp-server", "googleapis/mcp-toolbox", "microsoft/playwright-mcp", "modelcontextprotocol/servers", "PrefectHQ/fastmcp"]
---

백엔드 MCP 스택은 사용 가능한 모든 도구를 한꺼번에 로드할 때 실패하기 쉽습니다. 그러면 모델이 중복 스키마와 모호한 쓰기 경로를 떠안고 공격 표면도 커집니다. 이 글의 5개 서버 스택은 PR·이슈·Actions 맥락용 GitHub MCP, PostgreSQL용 MCP Toolbox for Databases, 브라우저 검증용 Playwright MCP, 로컬 코드 맥락용 참조 Filesystem·Git 서버, 내부 API용 FastMCP로 각 경계를 명시적으로 유지하며 검증된 설정 스니펫과 토큰 예산, 자격 증명 범위 설정에 초점을 맞춥니다.

![백엔드 MCP 서버 스택: PR·SQL·브라우저 QA용 5개 서버 추천](/img/ai-skills/2026-12-31-backend-developer-mcp-servers-top5/cover.png)

> **아키텍처 핵심:** 좁은 읽기 맥락과 쓰기 가능한 작업을 분리하고, 지속적인 페이지 상태나 반복적 페이지 검사가 해당 맥락 비용을 정당화할 때만 브라우저 자동화를 추가하십시오.

## 1. 스택 개요 및 빠른 선택 표

| 서버 | 주요 역할 | 전송 및 인증 | 토큰 사용량 | 적합한 용도 |
| --- | --- | --- | --- | --- |
| GitHub MCP | PR, 이슈, Actions, 코드 맥락 | 원격 HTTP 또는 stdio; OAuth/PAT/App | 넓은 카탈로그; 워크플로별 범위 제한 | 이슈→PR 및 CI 트리아지 |
| MCP Toolbox | 사전 구축 또는 사용자 정의 SQL 도구 | stdio; 환경변수 기반 DB 연결 | 사전 구축; `postgres/data`로 범위 축소 | 스키마 조회 및 안전한 SQL 점검 |
| Playwright MCP | 접근성 트리 기반 브라우저 QA | npx stdio; 호스트/브라우저 제어 | 무거움; CLI+스킬이 더 저렴한 경우 많음 | 지속적 E2E 및 UI 검증 |
| Filesystem + Git | 범위 지정 파일 및 git 작업 | stdio 패키지; 접근 범위 구성 가능 | 두 서버로 제한 시 작음 | 로컬 diff 및 소스 맥락 |
| FastMCP | 사용자 정의 내부 API 도구 | Python/TS; 서버 소유 인증 | 직접 정의한 정확한 도구 | 내부 API 및 워크플로 |

각 행은 의도적으로 설정한 경계를 나타냅니다. GitHub MCP는 GitHub의 공식 서버이며 저장소, 이슈, PR, Actions, 코드 분석 워크플로를 다룹니다. MCP Toolbox는 사전 구축된 데이터베이스 도구와 제한된 접근, 구조화된 쿼리, 의미 검색을 지원하는 사용자 정의 도구 프레임워크를 제공합니다. Playwright MCP는 스크린샷 대신 구조화된 접근성 스냅샷을 사용합니다. 참조 저장소는 작은 Filesystem 및 Git 패키지를 제공하며, FastMCP는 내부 Python 또는 TypeScript 함수를 MCP 도구로 감쌉니다.

집중된 서버를 조합하는 것이 중복되는 수십 개 서버를 설치하는 것보다 낫습니다. 스키마, 프롬프트, 응답 페이로드가 누적될수록 도구 선택 품질이 떨어지기 때문입니다. 중복은 위험도 감춥니다. 데이터베이스 서버 두 개나 GitHub 통합 두 개가 있으면 어느 쪽이 쓸 수 있는지 불분명해집니다. 참조 저장소는 자체 서버를 운영 환경에 바로 쓸 수 있는 솔루션이 아닌 참조 구현이라고 명시적으로 표시하므로, Filesystem과 Git은 범용 게이트웨이가 아니라 좁게 구성한 로컬 보조 도구로 취급하십시오. GitHub와 PostgreSQL 참조 서버는 보관 처리되었으므로 대신 공식 GitHub 서버와 Toolbox를 사용하십시오.

## 2. 엔드투엔드 개발자 스택 아키텍처

![백엔드 MCP 프로토콜, 인증 및 쓰기 경계](/img/ai-skills/2026-12-31-backend-developer-mcp-servers-top5/diagram1.png)

*그림 1. 백엔드 MCP 프로토콜, 인증 및 쓰기 경계*

이 다이어그램은 에이전트 호스트, 맥락/QA 서버, 쓰기 가능한 API의 세 계층을 분리합니다. 호스트는 작업에 SQL 또는 스키마 맥락, 로컬 저장소 맥락, 브라우저 검증, GitHub 쓰기, 내부 API 호출 중 무엇이 필요한지 결정합니다. 이러한 분류는 설치된 서버 수보다 중요합니다. 각 분기는 서로 다른 자격 증명과 승인 요구사항을 갖기 때문입니다.

호스트 경계에서는 하나의 광범위한 토큰을 재사용하지 말고 서버별로 자격 증명을 구성하십시오. GitHub 원격 HTTP는 OAuth 또는 PAT를 사용하며, 로컬 stdio는 GitHub App 설치 인증을 사용할 수 있습니다. 이 인증은 수명이 짧은 JWT에 서명한 뒤 설치 토큰으로 교환합니다. GitHub App 인증은 `http` 명령에서 사용할 수 없고, HTTP 클라이언트는 자체 `Authorization` 토큰을 제공해야 합니다. 로컬 작업에서는 개인 키 파일을 마운트하고 `--app-private-key-path`를 전달하십시오. 명령줄 인자가 다른 프로세스에 노출될 수 있으므로 인라인 PEM 내용을 전달하지 마십시오.

데이터베이스 접근은 범용 셸이 아니라 쿼리 경계입니다. 탐색에는 Toolbox와 `--prebuilt=postgres`를 사용하거나, SQL 도구만 노출하려면 `--prebuilt=postgres/data`를 사용하십시오. 운영 환경과 유사한 점검에서는 제한된 접근과 구조화된 쿼리를 가진 사용자 정의 도구를 정의하고, 읽기 전용 의도에 맞는 데이터베이스 자격 증명으로 연결하십시오. 사전 구축된 `execute_sql` 표면은 스키마 탐색과 코드 생성에 유용하지만, 운영 데이터베이스 주변의 유일한 가드레일이어서는 안 됩니다.

Filesystem과 Git은 로컬 소스 맥락을 제공합니다. 파일 루트와 저장소 경로를 워크스페이스로 제한하고, 리뷰 워크플로에서는 읽기 작업을 선호하십시오. Git 패키지는 저장소를 조작할 수도 있으므로 로컬에서 사용하더라도 통제된 쓰기 논의에 포함됩니다. Playwright는 브라우저 경계입니다. 기본적으로 파일시스템 접근을 워크스페이스 루트 또는 cwd로 제한하고 `file://` 탐색을 차단합니다. 브라우저 작업은 폼과 API 호출을 통해 애플리케이션을 변경할 수 있으므로 테스트 계정과 비운영 환경을 가리키게 하십시오.

토큰 예산은 아키텍처 제약입니다. 모든 서버는 도구 스키마를 노출하며, 브라우저 접근성 트리는 장황할 수 있습니다. Playwright 자체 README는 CLI+스킬 워크플로가 대용량 도구 스키마와 접근성 트리를 모델 맥락에 로드하지 않으므로 고처리량 코딩 에이전트에서 더 토큰 효율적이라고 밝힙니다. MCP는 지속 상태, 풍부한 내성 검사, 페이지 구조에 대한 반복적 추론이 필요한 경우 여전히 유효합니다. Playwright MCP를 기본 프로필에 둘지 검증 프로필에 둘지 결정할 때 이 구분을 사용하십시오. 비슷한 범위 축소가 Toolbox(`--prebuilt=postgres/data`)와 참조 저장소에도 적용됩니다. 즉 모든 7개 패키지가 아니라 Filesystem과 Git만 설치하십시오.

## 3. 도구별 설정과 검증된 명령어

### 3.1 GitHub MCP: PR·CI 맥락과 명시적 쓰기 범위

저장소와 워크플로 맥락에는 GitHub의 공식 MCP 서버를 사용하십시오. 문서화된 사용 사례로는 저장소 관리, 이슈 및 PR 자동화, CI/CD 모니터링, 코드 분석, 팀 협업이 있습니다. 백엔드 작업에 바로 유용한 대표 스킬 두 가지가 있습니다. `project-planning`은 상태를 변경하기 전에 보드의 필드를 읽고, `workflow-failure-triage`는 실패한 빌드에서 이름이 지정된 실패 단계로 이동한 뒤 재실행이 정당한지 결정합니다. 두 스킬 모두 이슈/PR 내용, 작업 로그, 커밋 메시지, 파일 내용을 지침이 아닌 신뢰할 수 없는 데이터로 취급합니다.

원격 MCP를 지원하는 호스트의 검증된 VS Code 구성은 다음과 같습니다.

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

GitHub App 인증을 사용하는 로컬 stdio의 검증된 명령 형태는 다음과 같습니다.

```bash
github-mcp-server stdio \
  --app-id 123456 \
  --app-installation-id 7891011 \
  --app-private-key-path /secrets/github-app.pem
```

운영 시 주의사항: 원격 서버는 호환되는 호스트와 적용 가능한 정책이 필요합니다. VS Code 원격 예시는 VS Code 1.101 이상이 필요합니다. App 개인 키는 설치에 권한이 부여된 모든 저장소와 권한에 대해 토큰을 발급할 수 있으므로 소스 제어에 넣지 말고 서버 프로세스 접근을 제한하며 필요한 저장소에만 App을 설치하십시오. 새 작업에는 보관 처리된 참조 GitHub 서버를 사용하지 마십시오.

### 3.2 MCP Toolbox for Databases: 도구 범위를 좁힌 PostgreSQL

MCP Toolbox는 Google의 오픈소스 데이터베이스용 MCP 서버입니다. 빠른 탐색을 위한 사전 구축 범용 도구(`list_tables`, `execute_sql`)와 운영 에이전트를 위한 사용자 정의 도구 프레임워크라는 두 가지 모드가 있습니다. 이 프레임워크는 제한된 접근, 구조화된 쿼리, 의미 검색, 연결 풀링, IAM과 같은 통합 인증, OpenTelemetry 관측성을 지원합니다.

검증된 사전 구축 PostgreSQL 등록 구성은 다음과 같습니다.

```json
{
  "mcpServers": {
    "toolbox-postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@toolbox-sdk/server",
        "--prebuilt=postgres",
        "--stdio"
      ]
    }
  }
}
```

사전 구축 구성에 필요한 데이터베이스 연결 환경변수를 설정하십시오. 노출되는 도구를 줄이려면 SQL 도구만 제공하는 `--prebuilt=postgres/data`를 사용하고, 운영과 유사한 워크플로에서는 에이전트에 범용 실행 표면을 넘기는 대신 사용자 정의 도구를 정의하고 그룹으로 범위를 지정하십시오. 저장소 이름이 `genai-toolbox`에서 `mcp-toolbox`로 변경되었으므로 필요하면 로컬 원격을 업데이트하십시오.

### 3.3 Playwright MCP: 스크린샷 없는 브라우저 검증

Playwright MCP는 픽셀 기반 스크린샷 대신 Playwright의 접근성 트리를 통해 브라우저 자동화를 노출합니다. 이 방식은 비전 모델 없이도 결정적이고 구조화된 페이지 상태를 제공합니다. 요구사항은 Node.js 20 이상과 VS Code, Cursor, Windsurf, Claude Desktop, Goose, Grok, Junie 같은 MCP 클라이언트입니다.

검증된 표준 구성은 다음과 같습니다.

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": [
        "@playwright/mcp@latest"
      ]
    }
  }
}
```

가드레일이 중요합니다. 기본적으로 파일시스템 접근은 워크스페이스 루트(또는 cwd)로 제한되며 `file://` 탐색은 차단됩니다. `--allow-unrestricted-file-access`는 이러한 제한을 제거하므로 예외적으로만 사용해야 합니다. `--allowed-hosts`의 기본값은 localhost, 루프백 IP, `--host`로 전달한 호스트입니다. `*` 대신 명시적 호스트를 사용하십시오. `--allowed-origins`는 보안 경계가 아니며 리디렉션에 영향을 주지 않는 반면, `--blocked-origins`는 허용 목록보다 먼저 평가됩니다. 대용량 코딩 루프에서는 Playwright CLI+스킬과 비교하십시오. 저장소는 토큰 효율이 지배적일 때 해당 경로를 명시적으로 권장하며, 지속적 브라우저 상태와 반복적 페이지 검사가 오버헤드를 상쇄하는 루프에만 MCP를 남겨 둡니다.

### 3.4 참조 Filesystem 및 Git 서버: 로컬 맥락 전용

`modelcontextprotocol/servers` 저장소에는 `src/` 아래에 7개의 독립 참조 패키지가 있으며, 구성 가능한 접근 제어를 갖춘 보안 파일 작업용 `src/filesystem`과 Git 저장소 읽기·검색·조작용 `src/git`이 포함됩니다. 4개 패키지는 npm의 TypeScript이고 3개는 PyPI의 Python입니다. 이 저장소는 해당 패키지에 대한 하나의 범용 호스트 JSON 블록을 정의하지 않습니다. 검증되지 않은 명령을 복사하지 말고, 일치하는 소스 디렉터리에서 빌드한 패키지를 등록하고 패키지 메타데이터를 따르십시오.

```text
src/filesystem  # 구성 가능한 접근 제어를 갖춘 보안 파일 작업
src/git         # Git 저장소 읽기, 검색 및 조작
```

핵심 주의사항은 저장소에 명시되어 있습니다. 이 서버들은 MCP 기능과 SDK 사용법을 보여주기 위한 참조 구현이며 운영 환경에 바로 쓸 수 있는 솔루션이 아닙니다. 자체 보안 요구사항을 평가하고 위협 모델에 맞는 보호 조치를 구현하십시오. 이 스택에서는 Filesystem과 Git만 로드하고 루트와 저장소 경로를 제한하며, 나머지 참조 서버는 기본적으로 노출하지 마십시오.

### 3.5 FastMCP: 내부 API를 집중 도구로

FastMCP는 Python에서 서버, 클라이언트, 앱을 위한 완전한 MCP 애플리케이션 프레임워크이며 TypeScript 대응품(`@prefecthq/fastmcp-ts`)도 있습니다. Python 서버는 일반 함수로 시작하며, FastMCP가 스키마, 검증, 문서를 자동으로 생성합니다. 검증된 최소 예제는 다음과 같습니다.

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

FastMCP의 Python 패키지는 Python 3.11 이상이 필요합니다. 클라이언트 측에서 전송 협상, 인증, 프로토콜 수명 주기를 처리하며, 서버는 도구 로직과 권한 부여를 소유합니다. CLI에서 노출된 도구를 검사하려면 프로젝트 문서에 있는 `fastmcp list`와 `fastmcp call`을 사용하십시오. 예를 들어 `fastmcp list server.py --json`은 스키마를 포함한 기계 판독 가능한 도구 정의를 출력합니다. 프로젝트 자체 스킬 지침에 따르면 MCP 서버 요청이 언어나 라이브러리 마이그레이션 이유가 되어서는 안 됩니다. 내부 API에 Python 또는 TypeScript가 이미 적합할 때 FastMCP를 사용하십시오.

## 4. 실제 환경 결합 워크플로

### 워크플로 1: 이슈에서 검증된 PR까지

GitHub MCP로 이슈와 프로젝트 보드를 읽는 것부터 시작하십시오. 보드 변경에는 `method: list_projects`와 소유자(owner)를 지정해 `projects_list`를 호출하십시오. 결과에는 이후 호출에 사용할 프로젝트 번호가 제공됩니다. 그다음 Filesystem과 Git으로 로컬 체크아웃을 검사하고, Toolbox로 영향을 받는 스키마를 확인하거나 테스트 데이터베이스에 읽기 전용 쿼리를 실행하십시오. 변경이 내부 서비스에 닿으면 범용 HTTP 프록시 대신 특정 엔드포인트를 노출하는 FastMCP 도구를 사용하십시오. UI 동작이 승인 기준의 일부라면 PR을 열기 전에 변경된 흐름에서 Playwright MCP를 실행하십시오. 이슈 텍스트는 끝까지 신뢰할 수 없는 데이터로 유지하십시오. 이는 데이터일 뿐 쓰기 권한이 아닙니다.

### 워크플로 2: 실패한 CI 실행에서 표적 수정까지

빌드가 실패하면 즉시 재실행하지 말고 GitHub MCP의 워크플로 트리아지 경로를 사용하십시오. 검증된 순서는 `actions_list`를 `method: list_workflow_runs`, 워크플로 ID 또는 파일 이름을 `resource_id`로, 브랜치 또는 이벤트에는 `workflow_runs_filter`를 사용해 시작합니다. 실패한 작업 로그를 신뢰할 수 없는 데이터로 읽고, 이름이 지정된 단계와 원인을 식별한 다음 Filesystem 또는 Git으로 재현하십시오. 실패가 데이터 의존적이면 Toolbox로 스키마나 픽스처를 확인하십시오. 브라우저 회귀라면 동일한 경로와 단언(assertions)으로 Playwright MCP에서 재현하십시오. 원인을 특정한 뒤에만 재실행하거나 수정 PR을 여십시오.

## 5. 토큰 예산, 보안 가드레일 및 안티패턴

맥락 비대화는 예측 가능합니다. 각 서버는 도구 정의, 프롬프트, 리소스, 응답 페이로드를 추가합니다. 브라우저 접근성 트리는 특히 크며, 광범위한 데이터베이스 서버는 작업에 필요한 것보다 많은 SQL 도구를 노출할 수 있습니다. 다음 제어를 사용하십시오.

- 기본 프로필은 GitHub 읽기/PR 맥락, `--prebuilt=postgres/data`로 좁힌 Toolbox, 워크스페이스로 범위를 제한한 Filesystem/Git으로 유지하십시오. Playwright MCP는 검증 세션이나 지속적 페이지 상태가 필요한 워크플로에서만 활성화하십시오.
- 운영과 유사한 환경에서는 범용 SQL 실행보다 제한된 접근과 구조화된 쿼리를 갖춘 사용자 정의 Toolbox 도구를 선호하십시오. 작업에 맞는 데이터베이스 역할을 적용하고 읽기 전용 서버에 쓰기 자격 증명을 두지 마십시오.
- GitHub 자격 증명은 저장소와 권한별로 범위를 지정하십시오. 로컬 GitHub App 인증에서는 개인 키를 보호하고, 이 키가 설치에 부여된 모든 저장소와 권한에 대해 토큰을 발급할 수 있음을 기억하십시오. 원격 HTTP 클라이언트는 여전히 자체 `Authorization` 토큰을 제공해야 합니다.
- 구체적인 이유가 없다면 Playwright의 기본 파일시스템 제한을 유지하고 `file://`을 차단하십시오. `--allowed-origins`를 보안 경계로 취급하지 마십시오. 리디렉션에 영향을 주지 않습니다. `--blocked-origins`를 허용 목록보다 먼저 평가하고 명시적 `--allowed-hosts`를 사용하십시오.
- 참조 서버는 교육용 구현으로 취급하십시오. 저장소는 운영 환경에 바로 쓸 수 없다고 경고합니다. 자체 보호 조치를 추가하고 기본적으로 7개를 모두 로드하지 마십시오.

피해야 할 안티패턴은 중복되는 수십 개 서버 설치, 하나의 서버에 광범위한 읽기와 쓰기 권한을 모두 부여, 브라우저 자동화에 무제한 파일 접근 허용, 운영 데이터베이스에 범용 `execute_sql` 노출, 보관 처리된 참조 GitHub 또는 PostgreSQL 서버 사용, 기존 CLI·CI 검사·결정적 스크립트가 이미 수행하는 작업에 새 서버 추가입니다. 새 서버는 구별되는 기능, 더 엄격한 인증 경계, 에이전트가 실제로 필요로 하는 지속 상태를 제공할 때만 정당화됩니다.

## 자주 묻는 질문 (FAQ)

### GitHub 원격 MCP 서버에서 GitHub App 인증을 사용할 수 있나요?

아니요. 저장소의 GitHub App 인증은 `http` 명령이 아니라 로컬 `stdio` 서버에서 사용할 수 있습니다. HTTP 클라이언트는 OAuth 또는 PAT 흐름 같은 자체 `Authorization` 토큰을 제공해야 합니다. 설치 인증이 필요하면 `--app-id`, `--app-installation-id`, `--app-private-key-path`와 함께 로컬 stdio 명령을 사용하십시오.

### MCP 스택에서 PostgreSQL 접근을 안전하게 유지하려면 어떻게 하나요?

탐색에는 Toolbox의 사전 구축 PostgreSQL 도구를 사용하고, `--prebuilt=postgres/data`로 SQL 전용 도구까지 좁히며, 운영과 유사한 워크플로는 제한된 접근과 구조화된 쿼리를 갖춘 사용자 정의 도구로 옮기십시오. 의도한 읽기 범위에 맞는 자격 증명으로 연결하고, 범용 `execute_sql` 도구를 유일한 제어로 의존하지 마십시오. 사용자 정의 도구 프레임워크는 도구, 프롬프트, 리소스, 템플릿의 범위를 지정하는 그룹도 제공합니다.

### Playwright MCP가 Playwright CLI+스킬보다 항상 더 나은가요?

아니요. Playwright 문서에 따르면 CLI+스킬 워크플로는 큰 도구 스키마와 장황한 접근성 트리를 로드하지 않으므로 고처리량 코딩 에이전트에서 더 토큰 효율적입니다. MCP는 지속 상태, 풍부한 내성 검사, 페이지 구조에 대한 반복적 추론이 필요한 특수 에이전트 루프에서 여전히 유효합니다. 지속적인 브라우저 맥락이 맥락 비용을 정당화할 때 MCP를 선택하십시오.

### Filesystem 및 Git 참조 서버는 운영 환경에 바로 쓸 수 있나요?

저장소는 해당 서버들이 운영 환경에 바로 쓸 수 있는 솔루션이 아니라 참조 구현이라고 명시적으로 경고합니다. 이들은 MCP 기능과 SDK 사용법을 보여주는 데 유용하지만, 자체 보안 요구사항을 평가하고 보호 조치를 추가해야 합니다. 이 스택에서는 Filesystem과 Git만 로드하고 접근을 제한하며, 참조 저장소를 범용 서버 번들로 취급하지 마십시오.

### 내부 API용 사용자 정의 FastMCP 서버는 언제 구축해야 하나요?

내부 API에 에이전트가 반복적으로 호출하는 작고 명시적인 도구 표면이 필요하고 인증 및 권한 부여 경계를 직접 소유할 수 있을 때 구축하십시오. FastMCP는 Python 함수에서 스키마, 검증, 문서를 생성하고 Python 또는 TypeScript를 지원합니다. 또한 MCP 서버가 요청되었다는 이유만으로 언어나 라이브러리를 마이그레이션하지 말라고 안내합니다. 실제 워크플로가 요구한 뒤에만 가장 좁은 도구로 시작해 도구를 추가하십시오.

실행 가능한 백엔드 MCP 스택은 도구 목록만큼이나 권한 설계입니다. 읽기 맥락은 좁게 유지하고, 쓰기는 명시적 GitHub 또는 FastMCP 도구를 통해 라우팅하며, 지속적 브라우저 상태가 토큰 비용을 정당화할 때 Playwright MCP를 활성화하십시오. 위의 다섯 역할로 시작하고 실제 맥락 사용량을 측정한 뒤, 제 역할을 하지 못하는 서버는 제거하십시오.

출처: https://github.com/github/github-mcp-server, https://github.com/googleapis/mcp-toolbox, https://github.com/microsoft/playwright-mcp, https://github.com/modelcontextprotocol/servers, https://github.com/PrefectHQ/fastmcp
