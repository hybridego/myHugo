---
author: "Lionel.J"
title: "Playwright MCP와 Chrome DevTools MCP 비교: 속도·토큰·QA"
subtitle: "접근성 트리 자동화와 실시간 DevTools 프로토콜 검사: 토큰·디버깅·CI 적합성 비교"
description: "microsoft/playwright-mcp와 ChromeDevTools/chrome-devtools-mcp를 토큰 오버헤드, 디버깅 정확도, 크로스 브라우저 E2E, CI 및 로컬 QA 적합성 기준으로 비교합니다."
date: 2027-01-02T09:04:34+09:00
publishDate: 2027-01-02T09:04:34+09:00
lastmod: 2027-01-02T09:04:34+09:00
thumbnail: "/img/ai-skills/2027-01-02-playwright-mcp-vs-chrome-devtools-mcp/thumb.png"
image: ""
categories: ["AI"]
tags: ["AI", "MCP", "Automation", "Claude Code", "비교", "Skill"]
URL: "/2027/01/02/playwright-mcp-vs-chrome-devtools-mcp/"
draft: false
topic_key: "cmp:playwright-mcp-vs-chrome-devtools-mcp"
article_format: "comparison"
source_repos: ["microsoft/playwright-mcp", "ChromeDevTools/chrome-devtools-mcp"]
---

두 서버 모두 Model Context Protocol을 통해 LLM 코딩 에이전트에 브라우저를 노출하지만, 해결하려는 문제는 다릅니다. `microsoft/playwright-mcp`는 Playwright의 구조화된 접근성 스냅샷으로 페이지를 조작하며 Chrome, Firefox, WebKit, Edge를 대상으로 할 수 있고, `ChromeDevTools/chrome-devtools-mcp`는 Puppeteer와 Chrome DevTools 프런트엔드를 통해 실행 중인 Chrome 인스턴스를 구동해 네트워크, 콘솔, 성능 트레이스를 노출합니다. 선택 기준은 "어느 쪽이 더 빠른가"보다 에이전트에 결정론적 크로스 브라우저 상호작용이 필요한지, 아니면 깊은 런타임 내부 관찰이 필요한지에 더 가깝습니다.

![Playwright MCP와 Chrome DevTools MCP 비교: 속도·토큰·QA](/img/ai-skills/2027-01-02-playwright-mcp-vs-chrome-devtools-mcp/cover.png)

> 아키텍처 핵심: Playwright MCP는 토큰 효율적이고 결정론적인 엔진 전반의 페이지 상호작용을 최적화하고, Chrome DevTools MCP는 단일 실행 중 Chrome 세션의 관찰 가능성을 최적화합니다. 대부분 팀은 Playwright MCP를 기본 자동화 표면으로 실행하고, 실패 원인에 네트워크·콘솔·트레이스 증거가 필요할 때 Chrome DevTools MCP를 꺼내 쓰는 것이 좋습니다.

## 1. 빠른 결론과 항목별 비교표

| 차원 | Playwright MCP | Chrome DevTools MCP |
| --- | --- | --- |
| 핵심 엔진 | Playwright 접근성 트리 | Puppeteer + DevTools 프런트엔드 |
| 브라우저 범위 | chrome, firefox, webkit, msedge | Chrome 및 Chrome for Testing만 |
| 주요 출력 | 구조화된 a11y 스냅샷, 비전 없음 | 트레이스, 네트워크, 콘솔, 스크린샷 |
| 설치 방식 | `npx @playwright/mcp@latest` | `npx -y chrome-devtools-mcp@latest` |
| 에이전트 지침 | README + AGENTS.md, SKILL.md 없음 | 번들 SKILL.md 스킬 8개 + CLI |
| 텔레메트리 기본값 | 문서화된 사용량 보고 없음 | 사용량 통계 켜짐, CrUX 트레이스 URL |
| 최적 사용 상황 | 크로스 브라우저 E2E 및 QA 에이전트 | 로컬 디버깅 및 성능 분석 |

에이전트의 일이 *행동*일 때, 즉 여러 브라우저 엔진에서 클릭·입력·탐색·검증을 수행하고 결정론적 구조화 데이터가 픽셀 검사보다 우수할 때는 Playwright MCP를 선택하세요. 에이전트의 일이 *설명*일 때, 즉 요청 실패 이유, 발생한 콘솔 오류, 성능 트레이스가 LCP에 대해 보여 주는 내용을 밝혀야 할 때는 Chrome DevTools MCP를 선택하세요. 둘을 함께 실행하는 것은 정당합니다 — Playwright는 상호작용 루프, Chrome DevTools는 사후 분석용 — 하지만 각각 모델 컨텍스트에 도구 스키마를 추가하므로 영구적으로 켜 두기보다 작업별로 활성화하세요.

## 2. 아키텍처와 런타임 실행 모델

![Playwright MCP와 Chrome DevTools MCP 실행 라우팅](/img/ai-skills/2027-01-02-playwright-mcp-vs-chrome-devtools-mcp/diagram1.png)

*그림 1. Playwright MCP와 Chrome DevTools MCP 실행 라우팅*

두 서버는 해당 파이프라인의 모든 계층에서 다릅니다. Playwright MCP는 얇은 패키징 저장소입니다. `AGENTS.md`에 따르면 `cli.js`와 `index.js`는 고정된 `playwright-core` 알파 버전의 MCP 서버를 실행하고, 실제 서버와 도구는 업스트림 `microsoft/playwright`의 `packages/playwright-core/src/tools/`에 있습니다. README는 이 서버가 "스크린샷이나 시각적으로 튜닝된 모델의 필요성을 우회하면서 구조화된 접근성 스냅샷을 통해 LLM이 웹 페이지와 상호작용할 수 있게 한다"고 명시합니다. 접근성 트리를 픽셀 대신 사용하는 이 설계 선택은 토큰 효율성과 결정론성 모두의 원천입니다.

Chrome DevTools MCP는 그 반대입니다. `AGENTS.md`에 따르면 `src/` 아래 242개 파일, `tests/` 아래 92개 파일로 이루어진 크고 자체 완결적인 코드베이스가 `devtools-frontend` 내부에 있으며 Copybara를 통해 GitHub에 미러링됩니다. 자동화에는 Puppeteer를, 트레이싱과 검사에는 Chrome DevTools 프런트엔드를 사용합니다. README는 "Google Chrome과 Chrome for Testing만 공식 지원"하며 다른 Chromium 브라우저는 "사용자 판단에 따라" 동작한다고 밝힙니다. 페이지 범위 도구는 `list_pages` 또는 `new_page`에서 가져온 명시적 `pageId`를 요구하는데, 이는 Playwright MCP가 강제하지 않는 대상 지정 모델입니다.

지침 제공 방식도 갈립니다. Playwright MCP는 기여자용 `AGENTS.md`(`npm ci`로 빌드, `npx playwright test`로 테스트, `npm run roll`로 업스트림 수정 사항 롤)를 제공하고 `SKILL.md` 파일은 하나도 없습니다. Chrome DevTools MCP는 `chrome-devtools`, `chrome-devtools-cli`, `a11y-debugging`, `cookie-debugging`, `debug-optimize-lcp`, `inspect-in-devtools`, `memory-leak-debugging`, `troubleshooting` 등 8개 스킬을 제공하며 Claude Code, Codex, Copilot/VS Code, Gemini CLI용 플러그인으로 설치할 수 있습니다. 특히 Playwright 자체 README는 처리량이 높은 코딩 에이전트에는 MCP보다 별도 CLI+SKILLS 패키지를 권장하며, CLI 호출이 "대형 도구 스키마와 장황한 접근성 트리를 모델 컨텍스트에 로드하는 것을 피한다"고 주장합니다.

## 3. 비용, 토큰 경제성, 과금 트레이드오프

어느 저장소도 달러 가격을 문서화하지 않았으므로, 비용 분석은 문서화된 토큰 소비 메커니즘과 과금에 준하는 동작에 초점을 맞춰야 합니다. Playwright MCP README는 핵심 주장을 직접 제시합니다. CLI 호출은 대형 도구 스키마와 장황한 접근성 트리를 건너뛰기 때문에 MCP보다 "더 토큰 효율적"이며, MCP는 "영구 상태, 풍부한 내부 관찰, 반복적 추론의 이점을 얻는 특수한 에이전트 루프에 여전히 관련이 있다"는 것입니다. 문서화된 여러 플래그로 이 오버헤드를 조정할 수 있습니다. `--caps`는 선택적 기능(`vision`, `pdf`, `devtools`)을 제한하고, `--image-responses`는 `omit` 또는 `only`로 설정해 이미지 페이로드를 제어할 수 있으며, `--console-level`은 콘솔 상세도를 필터링하고, `--mobile`은 모바일 페이지가 "보통 더 가벼워 토큰을 절약한다"고 언급합니다.

Chrome DevTools MCP의 비용 프로필은 트레이스와 네트워크 페이로드, 그리고 자체 텔레메트리 기본값이 지배합니다. 사용량 통계(도구 호출 성공률, 지연 시간, 환경 정보)는 기본적으로 수집되며 `--no-usage-statistics`, `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` 환경변수, 또는 `CI` 환경변수로 비활성화합니다. 성능 도구는 `--no-performance-crux`를 전달하지 않으면 Google CrUX API에 트레이스 URL을 보낼 수 있습니다. `--slim` 플래그는 "기본 브라우저 작업 전용"의 축소된 도구 세트를 노출하며, 이는 스키마 오버헤드를 줄이는 문서화된 수단입니다.

| 비용 동인 | Playwright MCP 메커니즘 | Chrome DevTools MCP 메커니즘 | 최적화 수단 |
| --- | --- | --- | --- |
| 도구 스키마 크기 | 전체 MCP 스키마, README는 CLI+SKILLS 권장 | 전체 도구 세트, `--slim`이 도구 축소 | 단순 작업에는 CLI 또는 `--slim` |
| 페이지 표현 | 접근성 트리 스냅샷, 비전 없음 | 스냅샷, 스크린샷, 트레이스 | `--image-responses omit`, 트레이스 회피 |
| 콘솔 상세도 | `--console-level`이 메시지 필터링 | 소스 맵 포함 콘솔 메시지 | 임계값 상향, 필요 시 조회 |
| 세션 지속성 | `--idle-timeout`이 유휴 브라우저 종료 | 영구 프로필, 호출 시 자동 시작 | 유휴 시간 조정, 프로필 격리 |
| 외부 텔레메트리 | 문서화된 것 없음 | 사용량 통계 + CrUX 트레이스 URL | `--no-usage-statistics`, `--no-performance-crux` |

## 4. 설정, MCP 통합 및 실습 워크플로

Playwright MCP의 표준 설정(README 기준):

```js
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

Chrome DevTools MCP의 표준 설정(README 기준):

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

### 시나리오 1: Playwright MCP로 크로스 브라우저 E2E 스모크 테스트

서버를 명시적 엔진과 헤드리스 모드로 설정한 다음, 에이전트가 탐색하고 상호작용하게 하세요:

```js
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--browser", "firefox", "--headless"]
    }
  }
}
```

내부적으로 서버는 고정된 `playwright-core` 알파를 통해 Firefox를 실행하고 각 도구 호출마다 접근성 트리 스냅샷을 반환합니다. README는 이 고정 버전이 "업스트림 `main`의 최신 팁보다 오래되었다"고 언급하므로, 수정 사항은 이 저장소가 아니라 업스트림 롤을 통해 들어올 것으로 예상해야 합니다. 주의점: 헤디드 모드가 기본이며, `--idle-timeout`은 헤드리스 브라우저에서는 1시간이 기본이지만 헤디드 브라우저에서는 기본 적용되지 않습니다 — CI에서 명시적으로 설정하세요.

### 시나리오 2: Chrome DevTools MCP로 성능 및 콘솔 트리아지

README의 첫 번째 프롬프트는 표준 스모크 테스트입니다:

```
Check the performance of https://developers.chrome.com
```

클라이언트가 Chrome을 열고 성능 트레이스를 기록하며, 서버는 브라우저가 필요한 첫 도구 호출 시 자동으로 브라우저를 시작합니다. 접근성(a11y) 작업의 경우 `a11y-debugging` 스킬은 `take_snapshot`이 "보조 기술이 '보는' 것을 나타내는" 접근성 트리를 반환한다고 문서화하며, 이는 시각적 숨김보다 신뢰할 수 있는 진실의 원천이 됩니다. 주의점: 페이지 범위 도구에는 `list_pages`에서 얻은 `pageId`가 필요하고, 이에 상응하는 CLI는 전역 설치가 필요합니다:

```sh
npm i chrome-devtools-mcp@latest -g
chrome-devtools navigate_page 1 --url "https://developers.chrome.com"
chrome-devtools take_screenshot 1 --filePath screenshot.png
chrome-devtools stop
```

### 시나리오 3: 이미 실행 중인 Chrome에 연결

두 서버 모두 이미 실행 중인 브라우저에 연결하는 기능을 지원합니다. Playwright MCP는 `--cdp-endpoint <endpoint>`(`--cdp-timeout` 포함, 기본 30000ms) 또는 Playwright Extension이 설치된 Edge/Chrome용 `--extension`을 제공합니다. Chrome DevTools MCP의 클라이언트 설정 가이드는 Antigravity용으로 `--browser-url=http://127.0.0.1:9222`를 제시하며, 이 방식에서는 서버가 "브라우저 인스턴스를 자동으로 시작하지 않는다"고 명시합니다. 주의점: 공유 브라우저를 사용하면 두 서버가 동일한 프로필 상태를 보게 됩니다 — Playwright MCP에서 `--isolated`를 사용해 프로필을 메모리에 유지하세요.

## 5. 프로덕션 가드레일과 선택 플레이북

Playwright MCP는 안전 경계를 명시적으로 문서화합니다. 파일 접근은 기본적으로 작업 공간 루트로 제한되며, `--allow-unrestricted-file-access`를 전달하지 않으면 `file://` 탐색이 차단됩니다. `--allowed-hosts`의 기본값은 localhost와 루프백 IP입니다. 특히 README는 `--allowed-origins`와 `--blocked-origins`가 "보안 경계로 작동하지 않으며 리디렉션에 영향을 주지 않는다"고 경고합니다. `--no-sandbox`는 프로세스 샌드박싱을 비활성화하므로 최후의 수단이어야 합니다. 더 깊은 검토를 위해 저장소에 `SECURITY_MODEL.md`가 있습니다.

Chrome DevTools MCP README에는 직설적인 면책 문구가 있습니다. 이 서버는 "브라우저 인스턴스의 콘텐츠를 MCP 클라이언트에 노출하여 클라이언트가 브라우저나 DevTools의 모든 데이터를 검사, 디버그, 수정할 수 있게 한다"는 것입니다. MCP 클라이언트와 민감한 데이터를 공유하지 마세요. 브라우저 지원은 사실상 Chrome 전용이며, `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS`가 설정되지 않으면 업데이트 확인이 npm 레지스트리에 접속합니다. 스킬은 특정 버전의 도구를 설명하므로 오래된 스킬은 "에이전트에게 변경된 도구나 매개변수를 사용하라고 지시할 수 있다" — 업그레이드할 때마다 다시 복사하세요.

| 팀 유형 | 권장 기본 도구 | 근거 |
| --- | --- | --- |
| 1인 개발자, 로컬 디버깅 | Chrome DevTools MCP | 한 세션에서 트레이스, 콘솔, 네트워크 |
| 크로스 브라우저 QA 파이프라인 | Playwright MCP | `--browser`로 firefox/webkit/msedge |
| 보안이 엄격한 기업 | Playwright MCP | 작업 공간 루트 파일 제한, 호스트 허용 목록 |
| 성능 중심 팀 | Chrome DevTools MCP | 트레이스 기록, LCP 스킬, CrUX 필드 데이터 |
| 하이브리드 멀티 에이전트 워크플로 | 둘 다, 작업별 범위 지정 | Playwright는 행동, DevTools는 진단 |

## 자주 묻는 질문 (FAQ)

### Playwright MCP에는 비전 지원 모델이 필요한가요?

아니요. README에 따르면 이 서버는 접근성 스냅샷을 통해 "순전히 구조화된 데이터"로 동작하며 스크린샷과 시각적으로 튜닝된 모델을 우회합니다. 비전은 `--caps vision`으로 선택적으로 활성화합니다.

### Chrome DevTools MCP로 Firefox나 WebKit을 자동화할 수 있나요?

공식적으로는 아닙니다. README는 "Google Chrome과 Chrome for Testing만 공식 지원"한다고 밝히며, 다른 Chromium 기반 브라우저는 "동작할 수 있지만 보장되지 않는다"고 합니다. Firefox나 WebKit에는 Playwright MCP의 `--browser` 플래그를 사용하세요.

### Playwright README가 자체 MCP 서버보다 CLI를 권장하는 이유는 무엇인가요?

CLI 호출이 "대형 도구 스키마와 장황한 접근성 트리를 모델 컨텍스트에 로드하는 것을 피한다"는 점 때문입니다. MCP는 영구 상태와 페이지 구조에 대한 반복적 추론이 필요한 에이전트 루프에 여전히 권장됩니다.

### Chrome DevTools MCP가 텔레메트리를 보내지 않게 하려면 어떻게 하나요?

args에 `--no-usage-statistics`를 전달하거나 `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` 또는 `CI`를 설정하세요. 별도로 `--no-performance-crux`를 추가하면 트레이스 URL이 CrUX API로 전송되는 것을 막을 수 있습니다.

### 각 서버에는 어떤 Node.js 버전이 필요한가요?

Playwright MCP는 README와 `package.json`의 `engines`에 따라 Node.js 20 이상이 필요합니다. Chrome DevTools MCP는 Node.js LTS 버전과 최신 안정 Chrome 이상이 필요합니다.

### 두 서버를 동일한 실행 중 Chrome 인스턴스에 연결할 수 있나요?

예. Playwright MCP는 `--cdp-endpoint` 또는 `--extension`을 사용하고, Chrome DevTools MCP는 `--browser-url`을 사용합니다. 연결 모드에서는 어느 쪽도 브라우저를 대신 실행하지 않으며, 둘 다 동일한 프로필 상태를 관찰합니다.

Playwright MCP는 결정론적 크로스 브라우저 자동화를 위한 더 안전한 기본값이고, Chrome DevTools MCP는 실행 중인 Chrome 세션에서 실제로 무슨 일이 일어났는지 진단하는 더 날카로운 도구입니다. 각 서버를 현재 작업에 맞게 범위를 정하면 둘을 함께 실행해도 토큰 오버헤드는 관리 가능한 수준으로 유지됩니다.

출처: https://github.com/microsoft/playwright-mcp, https://github.com/ChromeDevTools/chrome-devtools-mcp
