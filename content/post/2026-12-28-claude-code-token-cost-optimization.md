---
author: "Lionel.J"
title: "Claude Code 토큰 비용 절감: 컨텍스트 압축·MCP 정리·Headroom 설정"
subtitle: "범위 지정 지침·MCP 정리·Headroom 압축으로 Claude Code 토큰 낭비 진단·절감"
description: "대용량 도구 출력과 MCP 확산으로 인한 Claude Code 토큰 낭비를 진단한 뒤, 범위 지정 지침과 세션 주기, Headroom 압축을 적용해 입력 토큰을 줄이는 실전 방법을 설명합니다."
date: 2026-12-28T09:04:19+09:00
publishDate: 2026-12-28T09:04:19+09:00
lastmod: 2026-12-28T09:04:19+09:00
thumbnail: "/img/ai-skills/2026-12-28-claude-code-token-cost-optimization/thumb.png"
image: ""
categories: ["AI"]
tags: ["AI", "Claude Code", "MCP", "가격", "트러블슈팅", "Skill"]
URL: "/2026/12/28/claude-code-token-cost-optimization/"
draft: false
topic_key: "recipe:claude-code-token-cost-optimization"
article_format: "troubleshooting"
source_repos: ["anthropics/claude-code", "headroomlabs-ai/headroom"]
---

Claude Code 세션은 하나의 거대한 프롬프트보다 장황한 도구 출력, 선택적 MCP 서버, 오래된 대화 턴이 쌓이면서 비용이 상승하는 경우가 많습니다. 실용적인 해법은 지배적인 컨텍스트 소스를 찾아 모델 호출 전에 압축하고 항상 로드되는 지침을 작게 유지하는 측정 루프입니다. 이 가이드는 가격 가정 없이 Claude Code와 Headroom 저장소에서 직접 관찰 가능한 메커니즘과 명령만 다룹니다.

![Claude Code 토큰 비용 절감: 컨텍스트 압축·MCP 정리·Headroom 설정](/img/ai-skills/2026-12-28-claude-code-token-cost-optimization/cover.png)

> 아키텍처 핵심: Claude Code의 지침 표면(`CLAUDE.md`, 프로젝트 범위 MCP)을 간결하게 유지하고, Headroom의 프록시나 라이브러리로 도구 출력과 로그를 로컬에서 압축하며, 원시 페이로드를 매 턴 싣는 대신 가역 검색(`headroom_retrieve` / CCR)을 사용하세요.

## 1. 증상 진단 매트릭스: 왜 이런 일이 발생하는가

| 증상 / 오류 패턴 | 근본 원인 | 빠른 확인 명령 | 주요 해결 |
| --- | --- | --- | --- |
| 대용량 JSON/로그 도구 결과가 지배 | 원시 도구 출력이 컨텍스트에 잔존 | `headroom doctor` 후 `headroom perf` | `headroom wrap claude`; CCR 유지 |
| 선택형 MCP 추가 후 비용 급증 | 선택형 Serena/MCP 도구 등록됨 | `~/.claude.json` 확인 | `headroom unwrap claude`; 범위 재설정 |
| 매 턴 같은 오류와 사실 반복 | 루트 지침과 오래된 이력 | `wc -c CLAUDE.md`; `headroom perf` | `/compact`, `/clear`; `headroom learn` |
| 대시보드나 절감액이 보이지 않음 | 프록시 미실행 또는 세션 만료 | `headroom dashboard` | `headroom wrap claude` 실행 |
| 세션 간 에이전트가 수정을 잊음 | 수정 사항이 로컬에 저장되지 않음 | `headroom learn` | `CLAUDE.local.md` 작성 |

모든 Claude Code 요청은 현재 프롬프트보다 더 많은 것을 전달합니다. 시스템 지침, `CLAUDE.md` 같은 저장소 지침, 사용 가능한 도구 정의, 도구 결과, 이전 대화 턴이 포함됩니다. Headroom 저장소는 도구 출력, 로그, 파일, RAG 청크, 대화 이력의 압축을 설명하며, 라이브러리는 `compress_user_messages=True`가 아닌 한 사용자 메시지를 그대로 두고 도구 및 어시스턴트 메시지를 압축합니다. 이런 비대칭성이 중요합니다. 테스트 로그, JSON 페이로드, 파일 덤프가 많은 코딩 세션은 순수 채팅 세션보다 훨씬 더 큰 이점을 얻습니다.

MCP와 지침 파일은 두 번째 표면을 추가합니다. Headroom은 모든 MCP 클라이언트용으로 `headroom_compress`, `headroom_retrieve`, `headroom_stats`를 노출하며, 선택적 Serena 통합은 래핑된 프로젝트에 한해 `~/.claude.json`에 로컬 범위 MCP 서버를 등록합니다. `--code-memory-scope user`는 해당 등록 범위를 넓힙니다. 별도로 `CLAUDE.md`는 지속적인 프로젝트 지침이고, Headroom의 `skills/headroom/SKILL.md`는 언제 압축을 적용할지에 대한 좁은 트리거 파일입니다. 두 표면 중 하나라도 검토 없이 커지면 매 턴 그 비용을 치릅니다.

## 2. 실패 및 복구 루프 아키텍처

![Claude Code 컨텍스트 낭비: 진단에서 복구까지](/img/ai-skills/2026-12-28-claude-code-token-cost-optimization/diagram1.png)

*그림 1. Claude Code 컨텍스트 낭비: 진단에서 복구까지*

첫 번째 실패 경계는 원시 도구 출력이 터미널에서 모델 컨텍스트로 넘어가는 지점입니다. Headroom은 제공자 앞에 로컬 압축 계층을 삽입합니다. `ContentRouter`는 JSON에는 `SmartCrusher`, 소스 코드에는 `CodeCompressor`, 텍스트에는 `Kompress-v2-base`를 선택합니다. `CacheAligner`는 제공자 KV-캐시 접두사를 깨뜨릴 휘발성 콘텐츠를 표시하지만 프롬프트를 재작성하지는 않습니다. CCR은 원본을 로컬에 보관하므로 모델이 필요할 때 전체 텍스트를 검색할 수 있습니다. 저장소의 데모는 `FATAL` 줄을 보존하면서 10,144토큰 로그 덤프를 1,260토큰으로 압축합니다. 이는 보편적 보장이 아니라 프로젝트 데모로 다루어야 합니다.

두 번째 경계는 MCP 등록입니다. 선택적 Serena 경로는 의미론적 코드 탐색을 위한 실질적인 엔지니어링 이점이지만, 여전히 `~/.claude.json`에 도구와 설정이 있는 MCP 서버입니다. 로컬 범위는 래핑된 프로젝트로 노출을 제한하므로 사용자 범위보다 안전합니다. 프로젝트가 더 이상 필요로 하지 않으면 `headroom unwrap claude`가 등록을 제거합니다. Headroom 저장소는 도구 출력, 로그, 파일, RAG 청크, 이력을 중심으로 설계되어 있으므로 MCP 도구 정의 자체를 압축한다고 가정하지 말고, 대신 해당 등록을 정리하세요.

세 번째 경계는 지침과 세션 상태입니다. Claude Code 저장소는 루트 `CLAUDE.md`, `.claude/commands`, 훅과 설정 예제를 유지합니다. 이들은 대화 기록이 아니라 지속적인 표면입니다. 대화 턴이 오래되면 `/clear`와 `/compact`가 대략적인 세션 제어 역할을 하며, `headroom learn`은 실패한 세션을 분석해 기본적으로 gitignore되는 `CLAUDE.local.md`에 수정 사항을 기록합니다. AWS 및 GCP용 Claude apps gateway 예제는 별도 계층입니다. `claude gateway`를 통해 Claude 트래픽을 Amazon Bedrock 또는 Agent Platform으로 라우팅하며 ID 및 데이터베이스 인프라를 포함합니다. 이들은 토큰 압축이 아니라 참조 배포입니다.

## 3. 단계별 수정과 설정 레시피

### 수정 1: Claude Code 래핑 및 라우팅 검증

**증상.** 대형 JSON, 스택 트레이스 또는 테스트 로그가 프롬프트를 지배하며 압축이 활성화되었는지 알 수 없습니다.

**정확한 명령/설정.**

```bash
uv tool install --python 3.13 "headroom-ai[all]"
headroom wrap claude
headroom doctor
headroom perf
headroom dashboard
```

**작동 방식.** `headroom wrap claude`는 로컬 프록시를 시작하고 코드 변경 없이 Headroom을 통해 라우팅되도록 구성된 Claude Code를 실행합니다. 프록시는 도구 출력과 로그가 모델에 도달하기 전에 압축합니다. `headroom doctor`는 라우팅 작동을 확인합니다. `headroom dashboard`는 프록시가 실행 중일 때 실시간 절감액을 보여주고, `headroom perf`는 성능 데이터를 노출합니다. 래핑 등록을 되돌리려면 `headroom unwrap claude`를 사용합니다.

**검증 확인.** 래핑된 세션이 시작된 후 `headroom doctor`를 실행한 다음 `headroom perf`와 `headroom dashboard`를 실행합니다. 대시보드에는 프록시가 활성 상태여야 합니다. 세션 범위 프록시가 아니라 지속적인 로컬 서비스가 필요하면 턴키 배포와 에이전트 구성을 위해 `headroom deploy`를 사용하거나, 특정 지속 서비스를 선택하려면 `headroom install apply`를 사용합니다.

**주의점.** `headroom wrap`은 세션 범위입니다. 프록시는 래핑된 에이전트가 실행 중이 아니고 유예 기간 동안 HTTP 또는 WebSocket 트래픽이 없으면 스스로 중지합니다. 기본값은 15분이며 `HEADROOM_WRAP_ORPHAN_GRACE_SECONDS`로 최소 60초까지 설정할 수 있습니다. Claude Code가 종료된 후에도 계속 수신 대기하는 것은 정상입니다. 이를 영구 설치와 혼동하지 마세요.

### 수정 2: 세션 주기 강제 및 지침 파일 범위 지정

**증상.** 대화가 계속 커지면서 에이전트가 같은 실패 명령, 오래된 스택 트레이스, 오래된 설계 메모를 반복해서 읽습니다. 루트 `CLAUDE.md`도 잡다한 내용의 저장소가 됩니다.

**정확한 명령/설정.**

```text
/clear
/compact
headroom learn
```

작업을 전환할 때 `/clear`, 긴 작업을 계속할 때 `/compact`, 기록할 가치가 있는 실패 세션 후에는 `headroom learn`을 사용합니다. 지속적인 저장소 규칙은 `CLAUDE.md`에 두고, `headroom learn`이 기본적으로 `CLAUDE.local.md`에 수정 사항을 기록하게 하거나, 수정 사항이 공유될 때는 `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `GROK.md`를 명시적으로 대상으로 지정합니다.

**작동 방식.** `/clear`는 작업 경계에서 작업 대화를 초기화합니다. `/compact`는 긴 대화를 더 작은 작업 요약으로 줄여 현재 작업을 계속할 수 있게 합니다. Headroom의 `SKILL.md`는 일반 매뉴얼 역할이 아니라 LLM으로 향하는 대규모 도구 출력이나 로그를 좁은 트리거로 명시하는 범위 지정 지침 설계를 보여줍니다. `headroom learn`은 실패에서 도출된 수정 사항을 기본적으로 gitignore되는 파일에 저장해 개인 또는 세션별 메모를 공유 저장소 지침 밖에 둡니다.

**검증 확인.** 정리 전후에 `wc -c CLAUDE.md`를 실행합니다. 실제 작업 후 `headroom perf`와 대시보드를 확인합니다. `CLAUDE.local.md`가 커밋되지 않고 로컬에 남아 있는지 확인합니다. 공유 파일에 대한 변경을 수락하기 전에 `headroom learn` 출력을 검토합니다.

**주의점.** `/compact`와 `/clear`는 대략적입니다. 지우기 전에 정확한 실패 명령, 종료 코드, 오류 줄을 로컬 메모에 기록하세요. Headroom의 가역 CCR 캐시는 압축된 도구 출력 원본을 보존하지만 조사 내용을 기록하는 대체물은 아닙니다. 또한 `headroom learn` 대상을 검토하세요. 모든 수정 사항을 공유 `CLAUDE.md`에 쓰면 제거하려는 동일한 비대화를 다시 만듭니다.

### 수정 3: MCP 등록 정리 및 Headroom 표면 하나 선택

**증상.** 선택적 Serena 또는 여러 MCP 서버를 활성화한 후 토큰 사용량이 증가합니다. 작업에는 여전히 파일 편집과 테스트만 필요한데 도구 표면은 커집니다.

**정확한 명령/설정.**

```bash
headroom wrap claude --code-memory serena
headroom wrap claude --code-memory serena --code-memory-scope user
headroom unwrap claude
headroom proxy --port 8787
```

의미론적 탐색이 MCP 표면을 감수할 가치가 있을 때만 `--code-memory serena`로 Serena를 활성화합니다. 기본 설정은 래핑된 프로젝트용으로 `~/.claude.json`에 Serena를 로컬 등록합니다. 모든 프로젝트에 필요할 때만 `--code-memory-scope user`를 사용합니다. MCP 클라이언트가 아니면 `headroom proxy --port 8787` 또는 `compress()` 라이브러리를 사용합니다. Headroom의 MCP 서버는 명시적 도구가 필요한 MCP 클라이언트에 `headroom_compress`, `headroom_retrieve`, `headroom_stats`를 노출합니다.

**작동 방식.** MCP 서버는 클라이언트에 도구를 노출하고 클라이언트는 언제 호출할지 결정합니다. 선택적 코드 탐색 서버는 가치 있을 수 있지만 프로젝트별로 정당화해야 하는 추가 표면입니다. Headroom의 MCP 도구는 페이로드 압축, CCR을 통한 원본 검색, 통계 확인을 명시적으로 제공합니다. Claude Code에는 래핑 프록시가 투명한 경로이고, TypeScript 앱에는 `npm install headroom-ai`와 실행 중인 프록시가 문서화되어 있습니다. Python 앱에서는 프로세스 내에서 `compress(messages, model="gpt-4o")`를 호출합니다.

**검증 확인.** 래핑 전후에 `~/.claude.json`에서 로컬 범위 등록을 확인합니다. `headroom doctor`를 실행한 다음 프록시가 활성 상태에서 `headroom dashboard`를 실행합니다. `headroom unwrap claude` 후 Headroom 또는 Serena 등록이 제거되었는지 확인합니다. 다시 필요하면 `headroom wrap claude`로 래핑 세션을 재시작합니다.

**주의점.** `headroom unwrap claude`는 선택적 Serena 경로를 포함한 등록을 제거하므로 코드 탐색 기능이 약해질 수 있습니다. 이는 종종 올바른 트레이드오프입니다. 모든 곳에서 `--code-memory-scope user`를 쓰지 말고 프로젝트별로 다시 활성화하세요. 또한 어떤 경로가 실제로 페이로드를 압축하는지 이해하지 않은 채 클라이언트를 명시적 MCP 워크플로와 별도 프록시 모두를 통해 라우팅하지 마세요. 워크플로당 하나의 표면을 선택하고 측정하세요.

## 4. 검증 체크리스트와 예방 가드레일

설정을 변경한 후 다음 확인을 실행합니다.

```bash
headroom doctor
headroom perf
headroom dashboard
```

제공자 키와 네트워크 없이 로컬 압축을 검증하려면 저장소의 오프라인 검사를 사용합니다.

```bash
HEADROOM_OFFLINE=1 python -c "from headroom import compress; log='\n'.join(f'INFO step {i} ok' for i in range(3000))+'\nFATAL disk full'; r=compress([{'role':'user','content':'What failed?'},{'role':'assistant','content':None,'tool_calls':[{'id':'c1','type':'function','function':{'name':'logs','arguments':'{}'}}]},{'role':'tool','tool_call_id':'c1','content':log}], model='gpt-4o'); print(r.tokens_before, '->', r.tokens_after, 'FATAL kept:', 'FATAL' in str(r.messages))"
```

`HEADROOM_OFFLINE=1`은 업데이트 확인, 모델 또는 가격표 다운로드, 비콘 트래픽을 비활성화합니다. 라이브러리는 API 키와 모델 다운로드가 필요 없습니다. 애플리케이션 코드에서는 프롬프트 길이로 판단하지 말고 `result.tokens_before`, `result.tokens_after`, `result.tokens_saved`를 로깅합니다. 앱이 `/v1/chat/completions` 스타일 경로를 제공하면 `headroom.integrations.asgi.CompressionMiddleware`가 관련 표면이고, 제공자를 호출하면 `compress()`를 사용합니다.

지속적인 가드레일:

- `CLAUDE.md`를 코드처럼 검토합니다. 지속적인 저장소 규칙만 남기고 개인 수정 사항은 `CLAUDE.local.md`로 옮깁니다.
- `~/.claude.json`의 MCP 등록을 목록화합니다. 기본값은 프로젝트 로컬 Serena로 두고 `--code-memory-scope user`는 예외로 사용합니다.
- Claude Code CI 보호 장치를 유지합니다. 이그레스 방화벽 러너 `ubuntu-24.04-firewall`, `mode: enforce`가 있는 `.github/egress-firewall.yaml`, `claude_args`의 `--permission-mode auto`, 필요 시 `--disallowedTools`, `claude-opus-4-6` 이상을 사용합니다. 저장소의 `workflow-hardening.yml`은 안전하지 않은 작업을 잡기 위해 존재합니다.
- 지속 배포에는 `headroom deploy` 또는 `headroom install apply`를 사용하고, 세션 범위 프록시가 재부팅 후에도 살아남는다고 의존하지 않습니다.
- `headroom dashboard`와 `headroom perf`로 절감액을 추적하고 회귀 테스트용 전후 로그 샘플을 보관합니다.

## 5. 트레이드오프와 접근법 전환 기준

Headroom 저장소의 주장은 중요하지만 워크로드별로 다릅니다. 코딩 에이전트에서 대략 20% 적은 토큰, JSON에서 60–95% 적은 토큰을 보이며, 10,144토큰에서 1,260토큰으로 줄이는 데모 같은 사례가 있습니다. 보편적인 50% 절감을 약속하지는 않습니다. 라이브러리는 `compress_user_messages=True`가 아닌 한 사용자 메시지를 그대로 두므로 채팅이 많은 세션은 도구가 많은 세션보다 이점이 적을 수 있습니다. `CacheAligner`는 휘발성 콘텐츠만 표시하고 프롬프트를 재작성하지 않습니다.

| 접근 방식 | 적합한 용도 | 주요 한계 | 전환 시점 |
| --- | --- | --- | --- |
| `headroom wrap claude` | 도구 출력이 많은 Claude Code 세션 | 세션 범위 프록시, 15분 유예 | 상시 사용은 `headroom deploy` |
| `headroom proxy --port 8787` | 모든 언어 클라이언트, 코드 변경 없음 | 별도 프로세스 실행 필요 | 코드 변경 가능 시 라이브러리 |
| Headroom MCP 서버 | 명시적 도구가 필요한 MCP 클라이언트 | MCP 도구 정의 세 개 추가 | 투명 래핑 또는 프록시 |
| `compress()` 라이브러리 | Python 앱, TS SDK는 프록시 필요 | 프로세스 내 호출은 앱 코드 변경 | 에이전트 세션은 래핑 |
| `/compact` & `/clear` | 작업 경계의 세션 위생 | 대략적이라 필요한 세부 정보 손실 가능 | 가역 아카이브는 CCR |
| Claude apps gateway | Bedrock/Agent Platform 조직 인증 | 참조 아티팩트이며 토큰 압축 아님 | 토큰 절감은 Headroom |

낭비가 어디에 있는지에 따라 접근 방식을 전환합니다. 지배적인 페이로드가 JSON이나 로그라면 프록시 경로부터 시작합니다. 앱 코드를 바꿀 수 있으면 `compress()`를 사용합니다. TypeScript SDK 클라이언트라면 npm 패키지가 메시지를 프록시로 보내므로 프록시를 사용합니다. 클라이언트가 MCP 네이티브라면 `headroom_compress`, `headroom_retrieve`, `headroom_stats`를 노출합니다. 존재한다는 이유만으로 두 번째 압축 표면을 추가하지 마세요. 문제가 도구 페이로드가 아니라 오래된 턴이라면 세션 주기를 먼저 고칩니다. 조직에 중앙화된 Bedrock 또는 Agent Platform 게이트웨이가 필요하면 AWS 또는 GCP 예제를 참조 아티팩트로 사용하고 토큰 압축은 Headroom에 둡니다.

## 자주 묻는 질문 (FAQ)

### `headroom wrap claude`는 Claude Code 설정을 영구적으로 변경하나요?

세션 범위입니다. 로컬 프록시를 시작하고 Headroom을 통해 라우팅되도록 구성된 Claude Code를 실행하며, 래핑된 에이전트나 트래픽이 없으면 유예 기간 후 프록시가 스스로 중지합니다. 등록을 제거하려면 `headroom unwrap claude`를 사용합니다. 상시 설정이 필요하면 `headroom deploy` 또는 `headroom install apply`를 사용합니다.

### Claude Code에는 Headroom의 MCP 서버와 프록시 중 무엇을 사용해야 하나요?

투명한 Claude Code 세션에는 `headroom wrap claude`를 통한 프록시 경로를 사용하세요. 코드 변경이 전혀 필요 없고 모델 호출 전에 압축하기 때문입니다. 클라이언트에 명시적 `headroom_compress`, `headroom_retrieve`, `headroom_stats` 도구가 필요하면 MCP 서버를 사용합니다. 절감액을 귀속시키고 실패를 디버깅할 수 있도록 워크플로당 하나의 표면을 선호하세요.

### API 키 없이 오프라인으로 압축을 어떻게 검증할 수 있나요?

`HEADROOM_OFFLINE=1`을 설정하고 저장소의 오프라인 검사를 실행합니다. 프로세스 내에서 `compress()`를 사용해 `tokens_before`, `tokens_after`, `FATAL` 생존 여부를 출력하며 네트워크, API 키, 모델 다운로드가 필요 없습니다. 그런 다음 프록시 경로를 구성한 뒤 `headroom doctor`를 실행합니다.

### `CLAUDE.md`와 `CLAUDE.local.md`에는 각각 무엇이 들어가야 하나요?

지속적인 저장소 규칙은 `CLAUDE.md`에 둡니다. Claude Code 저장소 자체도 보안 강화 지침을 위해 루트 `CLAUDE.md`를 사용합니다. `headroom learn`이 실패 세션 수정 사항을 기본적으로 gitignore되는 `CLAUDE.local.md`에 쓰게 하세요. 공유 `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `GROK.md`를 대상으로 지정하기 전에 모든 변경을 검토하세요.

### 코드 탐색을 망가뜨리지 않고 선택적 MCP 서버를 정리하려면 어떻게 하나요?

`~/.claude.json`에서 로컬 범위 등록을 확인하고 `headroom unwrap claude`로 Headroom의 선택적 Serena 등록을 제거합니다. 의미론적 탐색이 MCP 표면을 감수할 가치가 있을 때 `headroom wrap claude --code-memory serena`로 프로젝트별 Serena를 다시 활성화합니다. 모든 프로젝트에 필요할 때만 `--code-memory-scope user`를 사용합니다.

### Headroom은 50% 토큰 비용 절감을 보장할 수 있나요?

아니요. 저장소는 코딩 에이전트에서 약 20% 적은 토큰, JSON에서 60–95% 적은 토큰, 구체적 데모를 보고하지만 이는 프로젝트 주장이며 모든 저장소에 대한 보장이 아닙니다. `tokens_saved`, `headroom perf`, 실시간 `headroom dashboard`를 측정하고 대표 로그에서 답변 품질을 검증하세요. 저장소의 “같은 답변” 주장도 자체 회귀 검사가 필요합니다.

가장 큰 스트림부터 줄이는 것으로 시작하세요. Claude Code를 래핑하고 `headroom doctor`와 `headroom dashboard`로 라우팅을 확인한 다음 선택적 MCP와 지침 비대화를 정리합니다. 백분율 절감을 예산에 반영하기 전에 자체 워크로드에서 `tokens_saved`를 측정하고, 압축이 필요한 세부 정보를 잃는 경우를 위해 CCR에 가역 원본을 보관하세요.

출처: https://github.com/anthropics/claude-code, https://github.com/headroomlabs-ai/headroom
