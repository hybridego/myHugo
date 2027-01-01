---
author: "Lionel.J"
title: "Cursor, Claude Code, Codex 워크플로·비용·팀 도입 비교"
subtitle: "IDE 우선 diff 리뷰와 터미널 에이전트 실행, 공유 SKILL.md"
description: "Cursor, Claude Code, Codex CLI의 런타임 모델, 과금 경로, SKILL.md 이식성과 하이브리드 팀 도입을 비교하고, IDE diff 리뷰와 터미널 에이전트 실행의 선택 기준을 실무 워크플로·비용 관점에서 정리한다."
date: 2027-01-01T09:04:34+09:00
publishDate: 2027-01-01T09:04:34+09:00
lastmod: 2027-01-01T09:04:34+09:00
thumbnail: "/img/ai-skills/2027-01-01-cursor-vs-claude-code-vs-codex-workflow/thumb.png"
image: ""
categories: ["AI"]
tags: ["AI", "Claude Code", "Codex", "Cursor", "비교", "가격"]
URL: "/2027/01/01/cursor-vs-claude-code-vs-codex-workflow/"
draft: false
topic_key: "cmp:cursor-vs-claude-code-vs-codex-workflow"
article_format: "comparison"
source_repos: ["anthropics/claude-code", "openai/codex", "anthropics/skills"]
---

Cursor, Claude Code, Codex CLI는 같은 제품군처럼 자주 비교되지만 스택에서 차지하는 층이 다르다. Cursor는 IDE 우선 에디터 표면이고, Claude Code와 Codex CLI는 저장소를 읽고 명령을 실행하며 자연어로 git 워크플로를 구동하는 터미널 상주 코딩 에이전트다. 실무 판단은 "무엇이 이기느냐"가 아니라, diff 리뷰 인체공학에 맞는 실행 표면이 무엇인지, 그리고 지시 파일을 셋 모두에서 어떻게 이식 가능하게 유지할지가 핵심이다.

![Cursor, Claude Code, Codex 워크플로·비용·팀 도입 비교](/img/ai-skills/2027-01-01-cursor-vs-claude-code-vs-codex-workflow/cover.png)

> 아키텍처 요점: `CLAUDE.md`, `AGENTS.md`, `SKILL.md`를 이식 가능한 계약 층으로 두고, IDE 대 터미널 선택은 diff를 어디서 리뷰할지에 대한 별개의 되돌릴 수 있는 결정으로 취급하라.

## 1. 한눈에 보는 결론과 비교 매트릭스

| 축 | Cursor (IDE 우선) | Claude Code (터미널 에이전트) | Codex CLI (터미널 에이전트) |
| --- | --- | --- | --- |
| 실행 표면 | 에디터 통합 채팅·diff 뷰 | 터미널, IDE, GitHub `@claude` | 터미널 CLI, IDE 확장, `codex app` |
| 설치 경로 | 에디터 인스톨러 | `curl`, `brew`, `winget`, `irm` | `curl`, `npm`, `brew`, `codex app` |
| 인증 / 과금 | 에디터 구독 | Anthropic 계정 또는 API 키 | ChatGPT 플랜 로그인 또는 API 키 |
| 지시 파일 | 에디터 프로젝트 규칙 | `CLAUDE.md` + `.claude/commands` | `AGENTS.md` + `SKILL.md` 자산 |
| 스킬 이식성 | `SKILL.md` 폴더 소비 | `/plugin` 마켓플레이스 | 번들 `SKILL.md` 샘플 자산 |
| 안전 / 샌드박스 | 에디터 범위 승인 | `--permission-mode auto`, egress 방화벽 | `config.toml` 샌드박스·승인 |
| 적합 개발자 | 리뷰 중심, UI 작업 | 터미널 네이티브, CI 중심 팀 | ChatGPT 구독 팀, Rust/SDK |

결정적인 엔지니어링 트레이드오프는 주의를 어디에 쓰느냐다. Cursor는 익숙한 에디터 창 안에서 diff를 리뷰하도록 최적화되어, 단일 파일이나 UI 컴포넌트를 반복하며 인라인 수락/거부를 원할 때 따라오기 어렵다. Claude Code와 Codex CLI는 "실패 테스트를 고치고, 호출부를 갱신하고, 커밋하라"처럼 작업 전체를 위임한 뒤 결과를 git diff로 리뷰하는 쪽에 최적화되어 있다.

병목이 시각적 리뷰와 점진적 편집이면 Cursor를 고르라. 병목이 다중 파일 리팩터, git 워크플로 자동화, CI 연동이면 Claude Code 또는 Codex CLI를 고르라. 둘 다 도입하는 팀 대부분은 하이브리드로 끝난다. 무거운 작업은 터미널 에이전트, 최종 diff 패스는 IDE다.

## 2. 아키텍처와 런타임 실행 모델

![Claude Code·Codex CLI 지시 파일과 실행 표면 라우팅](/img/ai-skills/2027-01-01-cursor-vs-claude-code-vs-codex-workflow/diagram1.png)

*그림 1. Claude Code·Codex CLI 지시 파일과 실행 표면 라우팅*

Claude Code README는 이를 "터미널에 상주하며 코드베이스를 이해하고, 일상 작업 실행, 복잡한 코드 설명, git 워크플로 처리를 자연어 명령으로 수행해 더 빠르게 코딩하도록 돕는 에이전트형 코딩 도구"라고 설명한다. 터미널, IDE, 또는 GitHub의 `@claude` 멘션으로 실행된다. 저장소 루트에는 `CLAUDE.md`가 있으며, 이는 "이 저장소에서 작업하는 Claude Code와 다른 코딩 에이전트"를 위한 안내를 겸한다. 지시 파일이 에이전트에 종속되지 않도록 하려는 의도적 신호다.

Codex CLI는 "터미널에서 실행되는 코딩 에이전트"로 설명된다. 저장소는 Rust 비중이 큰 모노레포(`codex-rs/`, 파일 1만 개 이상)와 Python·TypeScript 바인딩이 있는 `sdk/` 디렉터리로 구성된다. `codex-rs/skills/src/assets/samples/` 아래에 샘플 `SKILL.md` 자산 7개를 포함하며, 그중 `review-agent` 스킬은 "지정된 코드 변경에 대해 읽기 전용, 결함 우선 리뷰"를 수행하고 파일 수정, 커밋 생성, 브랜치 푸시를 하지 말라고 명시한다.

지시 계층의 강조점은 다르다. Claude Code는 슬래시 커맨드 워크플로를 위해 `CLAUDE.md`와 `.claude/commands`에 기대며, `anthropics/skills` 저장소는 `agentskills.io`의 Agent Skills 표준을 문서화한다. Codex는 `AGENTS.md`(`docs/agents_md.md`에 문서화)와 `SKILL.md` 자산에 기대다. 둘 다 같은 `SKILL.md` 프론트매터 계약인 `name`과 `description`을 소비하며, 이것이 활용해야 할 이식성 이음새다.

실행 경계가 두 터미널 에이전트가 가장 갈라지는 지점이다. Claude Code의 `CLAUDE.md`는 세 가지 CI 보호를 문서화한다. egress 방화벽 러너(`runs-on: ubuntu-24.04-firewall`), `.github/egress-firewall.yaml`의 `mode: enforce` 네트워크 허용 목록, 그리고 `claude_args`로 전달되는 `--permission-mode auto`다. 권한이 필요한 도구 호출은 Claude Code의 안전 검토를 통과할 때만 실행된다. Codex는 `docs/sandbox.md`에서 샌드박스와 승인을, `docs/config.md`에서 설정을 다룬다. `requirements.toml`의 `allow_managed_hooks_only = true`는 사용자, 프로젝트, 세션 훅 설정을 무시하고 관리형 훅만 허용한다.

## 3. 비용, 토큰 경제, 과금 트레이드오프

어느 저장소도 달러 가격을 공개하지 않으므로, 정직한 비교는 과금 경로와 토큰 소비 메커니즘이다. Claude Code는 `curl`, `brew`, `winget`, `irm` 스크립트로 설치하며(README에서 npm 설치는 명시적으로 폐기), Anthropic 계정 또는 API 키로 인증한다. Codex CLI는 ChatGPT로 로그인해 Plus, Pro, Business, Edu, Enterprise 플랜의 일부로 Codex를 쓰라고 권하고, API 키 사용은 "추가 설정이 필요하다"고 적는다.

| 비용 요인 | Claude Code 방식 | Codex CLI 방식 | 최적화 레버 |
| --- | --- | --- | --- |
| 과금 경로 | Anthropic 계정 또는 API 키 | ChatGPT 플랜 또는 API 키 | 팀당 과금 표면 하나 |
| 컨텍스트 적재 | `CLAUDE.md` + `.claude/commands` | `AGENTS.md` + `SKILL.md` | 지시 파일을 짧게 |
| 스킬 오버헤드 | 플러그인 마켓 설치 | 번들 샘플 `SKILL.md` | `SKILL.md` 폴더 공유 |
| CI / 자동화 | `@claude` 액션, `claude_args` | 스크립트의 `codex` CLI | 승인 뒤에 CI 실행 |
| 안전 검토 | `--permission-mode auto` | `config.toml` 샌드박스 | 필요한 도구만 허용 |

두 도구 모두에서 가장 큰 숨은 비용 요인은 지시 파일의 비대함이다. 적재하는 모든 `CLAUDE.md`, `AGENTS.md`, `SKILL.md`가 매 턴 컨텍스트를 소비한다. `anthropics/skills` README는 스킬이 "Claude가 동적으로 로드하는 지시, 스크립트, 리소스 폴더"라고 명시한다. 동적 로딩이 핵심이므로 항상 로드되는 파일은 얇게 유지하고, 상세 내용은 필요 시 로드되는 스킬로 밀어라.

두 번째 레버는 서브에이전트와 리뷰 루프다. Codex의 `review-agent` 스킬은 의도적으로 읽기 전용·결함 우선이라, 파일을 수정하거나 추가 위임하지 않도록 지시되어 리뷰 패스가 저렴하다. Claude Code용 리뷰 스킬을 만든다면 같은 제약을 미러링하라. 읽기 전용, 커밋 없음, 푸시 없음.

## 4. 설치, MCP 연동, 실전 워크플로

각 저장소 README에서 확인한 설치 명령:

```bash
# Claude Code (MacOS/Linux 권장)
curl -fsSL https://claude.ai/install.sh | bash

# Homebrew로 Claude Code
brew install --cask claude-code

# Codex CLI (Mac/Linux)
curl -fsSL https://chatgpt.com/codex/install.sh | sh

# npm으로 Codex CLI
npm install -g @openai/codex

# Homebrew로 Codex CLI
brew install --cask codex
```

Claude Code 스킬 마켓플레이스는 도구 안에서 등록한다.

```
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
```

### 시나리오 1: 공유 SKILL.md로 다중 파일 리팩터

두 에이전트가 모두 소비할 수 있는 스킬 폴더를 하나 만든다.

```markdown
---
name: refactor-guard
description: 다중 파일 리팩터 중 호출부 갱신과 테스트 커버리지를 강제한다
---

# 리팩터 가드

1. 저장소 규칙을 위해 AGENTS.md 또는 CLAUDE.md를 읽는다.
2. 편집 전에 변경된 심볼의 모든 호출부를 나열한다.
3. 같은 패스에서 호출부와 테스트를 갱신한다.
4. 테스트 스위트를 실행하기 전에는 커밋하지 않는다.
```

내부적으로 Claude Code는 플러그인 메커니즘으로 이를 로드하고, Codex는 `SKILL.md` 자산으로 로드한다. 주의점: 두 도구 모두 `name`과 `description` 프론트매터 필드가 필요하므로, 그 두 줄은 도구 간에 동일하게 유지하고 본문은 도구별 지시가 필요할 때만 갈라지게 하라.

### 시나리오 2: `@claude`로 구동하는 CI 리뷰

Claude Code의 `CLAUDE.md`는 CI 패턴을 문서화한다. `ubuntu-24.04-firewall` 위의 워크플로 잡, `.github/egress-firewall.yaml`의 허용 목록, `claude_args`의 `--permission-mode auto`다. `claude.yml` 워크플로는 `@claude` 멘션에 응답하고, 액션은 그때 `--permission-mode acceptEdits`를 설정한다. 워크플로의 `--permission-mode auto`가 뒤에 오기 때문에 이를 대체한다. 주의점: Claude Code를 실행하는 잡이 잘못 구성되면 `workflow-hardening.yml`이 실패하므로, 워크플로를 편집할 때 세 가지 보호를 그대로 유지하라.

Codex의 대응은 `config.toml`의 샌드박스 정책과 함께 스크립트에서 `codex`를 실행하고, 읽기 전용 diff 리뷰에 `review-agent` 스킬을 쓰는 것이다.

## 5. 프로덕션 가드레일과 선택 플레이북

정직한 한계: Claude Code의 npm 설치는 폐기되었으므로 설치 방법을 `curl`/`brew`/`winget`/`irm` 스크립트에 고정하라. Codex CLI 단독 인스톨러는 기본적으로 `releases.openai.com`에서 받고 GitHub Releases로 폴백한다. `CODEX_INSTALLER_USE_RELEASES_OPENAI_COM=false`로 GitHub Releases를 강제할 수 있다. 두 도구 모두 사용 데이터를 수집한다. Claude Code README는 코드 수락·거부와 대화 데이터를 포함한 피드백 수집, 제한된 보존, 피드백을 모델 학습에 쓰지 않는 정책을 문서화한다.

보안 주의: Claude Code의 CI 강화는 egress 방화벽 러너와 허용 목록의 `mode: enforce`에 의존한다. Claude를 호출하는 잡을 다른 러너로 옮기지 마라. Codex의 `allow_managed_hooks_only = true`는 `requirements.toml`에서만 지원되며 `config.toml`에서는 지원되지 않는다.

팀 도입 매트릭스:

| 팀 프로필 | 권장 1순위 | 2순위 | 근거 |
| --- | --- | --- | --- |
| 솔로 개발자 | Cursor | Codex CLI | 빠른 인라인 리뷰, 저렴한 터미널 |
| 보안 엄격 기업 | Claude Code | Cursor | egress 방화벽 + `--permission-mode auto` |
| 하이브리드 멀티에이전트 | Claude Code + Codex | Cursor | 공유 `SKILL.md`, 과금 표면 분리 |

## 자주 묻는 질문 (FAQ)

### Claude Code와 Codex CLI는 같은 SKILL.md 파일을 공유할 수 있나?
가능하다. 둘 다 `name`과 `description` 프론트매터가 있는 `SKILL.md` 폴더를 소비한다. Claude Code는 플러그인 마켓플레이스로 로드하고, Codex는 `codex-rs/skills/src/assets/samples/` 아래에 샘플 `SKILL.md` 자산을 포함한다. 프론트매터는 동일하게 두고 본문은 도구에 종속되지 않게 유지하라.

### Claude Code는 여전히 npm으로 설치되나?
아니다. README는 `npm install -g @anthropic-ai/claude-code`를 명시적으로 폐기라고 표시한다. 대신 `curl`, `brew`, `winget`, `irm` 인스톨러를 권한다.

### 이미 ChatGPT 플랜이 있으면 Codex CLI 과금은 어떻게 되나?
Codex는 ChatGPT로 로그인해 Plus, Pro, Business, Edu, Enterprise 플랜의 일부로 쓰라고 권한다. API 키 사용도 지원되지만, 인증 문서 기준으로 추가 설정이 필요하다.

### Claude Code의 `--permission-mode auto`는 무엇인가?
CI 워크플로에서 `claude_args`로 전달하는 권한 모드다. 권한이 필요한 도구 호출은 Claude Code의 안전 검토를 통과할 때만 실행된다. `claude-opus-4-6` 또는 그 이후 모델이 필요하며, 그렇지 않으면 기본 권한 모드로 폴백한다.

### Codex CLI가 GitHub Releases에서 받게 강제할 수 있나?
가능하다. 인스톨러 스크립트를 실행하기 전에 `CODEX_INSTALLER_USE_RELEASES_OPENAI_COM=false`(또는 `0`/`no`)를 설정하면 된다.

### Cursor도 이 저장소들의 범위에 포함되나?
아니다. Cursor는 IDE 우선 에디터 표면이며, 여기서 확인한 출처는 Claude Code와 Codex CLI를 다룬다. 하이브리드 구성에서는 Cursor를 터미널 에이전트가 아니라 diff 리뷰 층으로 취급하라.

실무 결론: 공유 `SKILL.md`와 지시 파일 층을 표준으로 두고, 각 개발자가 자신의 리뷰 인체공학에 맞는 실행 표면을 고르게 하라. 도구별 과금 표면을 분리해 어떤 에이전트가 실제로 비용을 벌는지 측정하라.

출처: https://github.com/anthropics/claude-code, https://github.com/openai/codex, https://github.com/anthropics/skills
