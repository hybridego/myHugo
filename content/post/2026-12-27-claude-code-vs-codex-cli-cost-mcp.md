---
author: "Lionel.J"
title: "Claude Code vs Codex CLI: 비용·토큰·MCP 실전 비교"
subtitle: "과금 경로와 지침 체계, 가드레일이 모델 선택보다 도입 적합성을 좌우한다."
description: "Claude Code와 Codex CLI의 인증·과금·샌드박스·CLAUDE.md와 AGENTS.md·MCP 경계·팀 도입을 저장소에서 확인한 실무 관점으로 자세히 비교하고 도입 기준을 정리합니다."
date: 2026-12-27T09:04:19+09:00
publishDate: 2026-12-27T09:04:19+09:00
lastmod: 2026-12-27T09:04:19+09:00
thumbnail: "/img/ai-skills/2026-12-27-claude-code-vs-codex-cli-cost-mcp/thumb.png"
image: ""
categories: ["AI"]
tags: ["AI", "Agent", "Claude Code", "Codex", "MCP", "비교"]
URL: "/2026/12/27/claude-code-vs-codex-cli-cost-mcp/"
draft: false
topic_key: "cmp:claude-code-vs-codex-cli-cost-mcp"
article_format: "comparison"
source_repos: ["anthropics/claude-code", "openai/codex"]
---

Claude Code와 OpenAI Codex CLI는 둘 다 터미널에서 동작하지만, 검증된 저장소들이 제어 방식을 다르게 구성합니다. Claude Code는 `CLAUDE.md`, GitHub Action 강화, 플러그인, Bedrock 또는 Agent Platform 게이트웨이를 중심으로 하고, Codex CLI는 `AGENTS.md`, `SKILL.md` 패키지, SDK가 있는 Rust 코어, ChatGPT 플랜 로그인을 중심으로 합니다. 이 비교는 저장소에서 검증된 메커니즘만 다루며, 특히 MCP 등록과 가격 책정에서 공식 문서가 권위로 남아야 하는 지점을 표시합니다.

![Claude Code vs Codex CLI: 비용·토큰·MCP 실전 비교](/img/ai-skills/2026-12-27-claude-code-vs-codex-cli-cost-mcp/cover.png)

> 아키텍처 핵심: Claude Code는 GitHub Actions, 이그레스 제어, IAM 게이트웨이에 연결된 지침 주도 워크플로에 적합하며, Codex CLI는 Rust CLI, 관리형 훅, 범위 지정 스킬을 중심으로 한 ChatGPT 플랜 또는 API 키 워크플로에 적합합니다.

## 1. 빠른 결론과 항목별 비교 매트릭스

| 차원 | Claude Code | Codex CLI | 선택 신호 |
| --- | --- | --- | --- |
| 실행 표면 | 터미널, IDE, GitHub @claude | CLI, IDE 확장, codex app | 어느 표면이 루프를 소유하나? |
| 과금 및 인증 | Bedrock IAM 역할 기반 게이트웨이 | ChatGPT 플랜 또는 API 키 | 플랜 vs 클라우드 IAM 과금 |
| 지침 모델 | `CLAUDE.md` 지침 | `AGENTS.md` + `SKILL.md` | 저장소 vs 모듈형 규칙 |
| 자동화 | `claude-code-action`과 훅 | Rust 코어 + Python/TS SDK | GitHub CI vs 임베디드 SDK |
| 안전 제어 | 권한 모드, 이그레스 방화벽 | 샌드박스, 승인, 관리형 훅 | 명시적 정책 계층 |
| 최적 적합 | 클라우드 IAM 기반 GitHub 중심 팀 | ChatGPT 플랜 사용자, Rust/SDK 팀 | 조달과 CI에 맞춤 |

저장소, CI, 네트워크 규칙이 함께 이동해야 할 때 Claude Code를 선택하십시오: 문서화된 패턴은 `CLAUDE.md`, `anthropics/claude-code-action`, `--permission-mode auto`, 이그레스 방화벽 러너를 결합합니다. 개발자가 ChatGPT 플랜으로 인증해야 하고 Rust 기반 CLI에 Python 및 TypeScript SDK, `AGENTS.md`와 `SKILL.md` 패키징을 원할 때 Codex CLI를 선택하십시오. Claude가 풀 리퀘스트 자동화와 게이트웨이/IAM 과금을 담당하고 Codex가 로컬 반복 작업이나 읽기 전용 리뷰를 담당할 때 둘 다 실행하되, 지침 파일은 분리하십시오.

결정적 트레이드오프는 벤치마크 속도가 아니라 제어 평면 적합성입니다—어느 저장소도 비교 가능한 성능 벤치마크를 제공하지 않습니다. Claude Code의 검증된 엔터프라이즈 스토리는 GitHub Actions와 Amazon Bedrock 또는 Google Cloud Agent Platform 게이트웨이입니다. Codex CLI의 검증된 스토리는 플랜 또는 API 키 인증과 로컬 샌드박싱, 승인, 관리형 훅 정책입니다.

## 2. 아키텍처 및 런타임 실행 모델

Claude Code는 터미널 우선 에이전트이며 IDE에서도 실행되고 GitHub에서 `@claude` 멘션에 응답합니다. 설치는 npm에서 벗어나는 중입니다: README는 `npm install -g @anthropic-ai/claude-code`를 더 이상 권장하지 않음(deprecated)으로 표시하고 셸 설치 프로그램, Homebrew, WinGet을 권장하며, 이후 프로젝트 디렉터리에서 `claude`를 실행합니다. 컨텍스트와 정책은 Claude Code 및 다른 코딩 에이전트를 위한 지침으로 설명되는 `CLAUDE.md`를 통해 들어옵니다. 이 저장소에서 `CLAUDE.md`는 스타일 메모가 아니라 GitHub Actions용 시행 문서 역할을 합니다.

실행 경계는 세 계층을 사용합니다. 도구 권한은 `--permission-mode auto` 또는 `acceptEdits`, 허용 도구, `--disallowedTools`, 그리고 허용 도구에 포함되지 않은 권한 필요 호출에 대한 안전 검토에서 나옵니다. 네트워크 이그레스는 `ubuntu-24.04-firewall` 러너와 `mode: enforce`가 설정된 `.github/egress-firewall.yaml`로 제한됩니다. 모델 접근은 ECS/EKS 또는 Cloud Run/GKE의 `claude gateway` 바이너리를 통해 중앙화할 수 있으며, 업스트림으로 Amazon Bedrock 또는 Agent Platform, 인증으로 IAM 역할 또는 서비스 계정, RDS 또는 Cloud SQL, Secrets Manager 또는 Secret Manager를 사용합니다. 게이트웨이 구성은 컨테이너 이미지에 포함되며 AWS Terraform 흐름은 2회 적용(two-pass apply)을 사용합니다. 저장소에는 `.claude/commands`, `.claude-plugin`, `examples/hooks`, 설정 및 MDM 예시, `.devcontainer/init-firewall.sh`도 구체적인 확장 및 격리 표면으로 포함되어 있습니다.

Codex CLI는 대규모 `codex-rs/` Rust 코어, 별도 `codex-cli/` 패키지, Python 및 TypeScript SDK를 중심으로 구축됩니다. 독립 설치 프로그램은 `releases.openai.com`에서 가져오며 GitHub Releases를 폴백으로 사용합니다. 제품 표면은 CLI, VS Code·Cursor·Windsurf용 IDE 확장, `codex app`을 통한 데스크톱 앱, Codex Web에 걸쳐 있습니다. 인증은 명시적입니다: `codex`를 실행하고 Plus, Pro, Business, Edu 또는 Enterprise 플랜용 Sign in with ChatGPT를 선택하거나 추가 설정을 통해 API 키를 구성합니다.

지침은 `AGENTS.md`를 통해 로드되며, 재사용 가능한 동작은 name 및 description 프런트매터가 있는 `SKILL.md` 파일로 패키징됩니다. 샘플 `review-agent` 스킬은 적용 가능한 `AGENTS.md`를 읽고, 전체 diff를 검사하고, 테스트와 호출 지점을 확인하며, 파일 편집, 커밋, 푸시, 리뷰 댓글, 위임을 금지합니다. `imagegen` 스킬은 정확히 두 개의 최상위 모드가 있으며 SVG, 벡터, 코드 네이티브, 기존 아이콘 시스템 작업을 명시적으로 제외합니다. 관리 정책은 `requirements.toml`에 있습니다: `allow_managed_hooks_only = true`는 사용자, 프로젝트, 세션 훅을 무시하면서 requirements 및 관리 구성 계층의 관리형 훅은 허용합니다. 샌드박스와 승인 동작은 `docs/sandbox.md`가 참조하는 보안 문서에 위임됩니다.

아키텍처 대비는 명확합니다: Claude Code는 정책을 담은 클라이언트 + CI 액션 + 선택적 게이트웨이이고, Codex CLI는 네이티브 코어 클라이언트 + 플랜/API 인증 + 관리 구성입니다. Claude Code에는 `SKILL.md` 파일이 0개인 반면 Codex는 7개를 보고합니다; Claude는 플러그인, 명령, 훅을 강조하고 Codex는 `SKILL.md` 패키징과 관리형 훅을 강조합니다. 검증된 저장소 어느 쪽도 MCP 런타임 계약을 공개하지 않습니다.

## 3. 비용·토큰 경제성·과금 트레이드오프

어느 저장소도 달러 가격, 토큰당 요율, 벤치마크 토큰 수를 공개하지 않으므로 수치 비용 순위는 지어낸 것이 될 것입니다. 저장소는 과금 아키텍처와 비용 증폭 지점을 문서화합니다.

| 비용 동인 | Claude Code 메커니즘 | Codex CLI 메커니즘 | 최적화 레버 |
| --- | --- | --- | --- |
| 과금 경로 | Bedrock로 가는 게이트웨이 IAM | ChatGPT 플랜 로그인 | 조달에 맞춤 |
| API 대안 | 게이트웨이 서비스 계정 경로 | API 키, 추가 설정 | 키를 플랜과 분리 |
| 저장소 지침 | `CLAUDE.md` 지침 | 스킬용 `AGENTS.md` | 지침 범위 최소화 |
| CI 트리거 볼륨 | `@claude` 워크플로 작업 | CLI 또는 SDK 호출 | 트리거와 도구 제한 |
| 확장 로딩 | 플러그인, 명령, 훅 | `SKILL.md` 팩, 훅 | 실행되는 것만 활성화 |
| 참조 배포 | ECS/EKS, RDS, 시크릿 | 로컬 바이너리 설치 | 클라우드 지출 예산화 |

Codex CLI에는 문서화된 두 가지 과금 경로가 있습니다: Plus, Pro, Business, Edu 또는 Enterprise 플랜에 권장되는 Sign in with ChatGPT, 또는 추가 설정이 필요한 API 키. 플랜 로그인은 Codex를 ChatGPT 플랜 경계 안에 유지하는 반면 API 키 사용은 별도 자격 증명 경로를 도입합니다. Claude Code의 검증된 엔터프라이즈 경로는 게이트웨이 기반입니다: IAM 역할 인증을 쓰는 Amazon Bedrock 또는 서비스 계정 인증을 쓰는 Agent Platform이며, 관리형 데이터베이스와 시크릿 저장소와 함께 배포됩니다. 이러한 클라우드 리소스는 실제 비용 센터이며 AWS와 GCP 예시는 지원되는 프로덕션 환경이 아니라 적응해야 하는 참조 배포입니다.

토큰 소비는 저장소 인기가 아니라 컨텍스트 로딩과 루프 빈도에 의해 형성됩니다. Claude Code는 `CLAUDE.md` 지침을 로드하고 모든 `@claude` 멘션에서 실행될 수 있으며, Codex는 적용 가능한 `AGENTS.md`를 읽고 특화된 지침을 `SKILL.md` 파일로 패키징합니다. 검증된 자료는 컨텍스트 압축 설정, MCP 스키마 크기, 멀티 에이전트 토큰 예산을 문서화하지 않습니다. 실무적 레버는 저장소 지침을 짧게 유지하고, 작업당 도구와 훅을 제한하고, 리뷰/수정 위임 루프를 피하고—`review-agent`는 위임을 명시적으로 금지합니다—재무가 계량할 수 있는 과금 경로를 선택하는 것입니다. MCP 서버를 추가한다면 검증된 저장소가 MCP 회계를 제공하지 않으므로 자체 환경에서 스키마 및 도구 호출 오버헤드를 측정하십시오.

## 4. 설치·설정, MCP 통합 및 실전 워크플로

아래 설치 명령은 저장소 README에서 검증했습니다. 검증된 README나 매핑된 문서 파일 어느 쪽에도 MCP 서버 등록 명령이 공개되어 있지 않으므로 이 가이드는 추측 대신 `mcp add` 구문을 생략합니다; `code.claude.com/docs` 또는 `developers.openai.com/codex`를 사용한 뒤 검증한 정확한 버전을 기록하십시오.

```bash
# Claude Code: macOS/Linux recommended
curl -fsSL https://claude.ai/install.sh | bash

# Claude Code: Homebrew
brew install --cask claude-code

# Claude Code: npm is deprecated
npm install -g @anthropic-ai/claude-code

# Codex CLI: macOS/Linux
curl -fsSL https://chatgpt.com/codex/install.sh | sh

# Codex CLI: package managers
npm install -g @openai/codex
brew install --cask codex

# Start each CLI in your project directory
claude
codex
```

```powershell
# Claude Code on Windows
irm https://claude.ai/install.ps1 | iex
winget install Anthropic.ClaudeCode

# Codex CLI on Windows
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

### 시나리오 1: ChatGPT 플랜으로 표준화하는 개인 개발자

설치 및 인증:

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
codex
```

Sign in with ChatGPT를 선택합니다. 설치 프로그램은 `releases.openai.com`에서 다운로드하고 메타데이터나 자산을 사용할 수 없으면 GitHub Releases로 폴백합니다. GitHub Releases를 강제하려면 다음을 실행합니다:

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | CODEX_INSTALLER_USE_RELEASES_OPENAI_COM=false sh
```

`CODEX_INSTALLER_USE_RELEASES_OPENAI_COM`은 `0`과 `no`도 허용합니다. API 키 인증은 사용할 수 있지만 추가 설정이 필요합니다. 리뷰 작업에는 `review-agent` `SKILL.md` 패턴을 따르십시오: `AGENTS.md`를 읽고, 전체 diff를 검사하고, 편집이나 위임 없이 발견 사항을 반환합니다. 플랫폼 정책이 관리형 훅만 요구하면 `requirements.toml`에 `allow_managed_hooks_only = true`를 설정하십시오—`config.toml`이 아닙니다.

### 시나리오 2: 이그레스 방화벽 뒤 GitHub Actions의 Claude Code

로컬에 설치한 다음 `CLAUDE.md`와 GitHub Actions에 워크플로 정책을 기록합니다:

```bash
curl -fsSL https://claude.ai/install.sh | bash
claude
```

내부적으로 `@claude` 멘션은 Claude Code 액션을 호출합니다. 액션은 `--permission-mode acceptEdits`를 설정하지만, 이후 `claude_args`의 `--permission-mode auto`가 이를 대체합니다. 작업은 `ubuntu-24.04-firewall`에 유지하고, `.github/egress-firewall.yaml`을 `mode: enforce`로 유지하고, 필요한 도구만 허용하고, `--disallowedTools`를 보존하고, `claude-opus-4-6` 이상을 사용해야 합니다; 구형 모델은 기본 권한 모드로 폴백합니다. 엔터프라이즈 모델 접근을 위해 게이트웨이 참조를 배포하십시오: AWS는 ECS/EKS, RDS, Secrets Manager, Bedrock에 대한 IAM 역할 인증을 사용하고; GCP는 Cloud Run/GKE, Cloud SQL, Secret Manager, 서비스 계정 인증을 사용합니다. 두 예시 모두 적응이 필요한 참조 배포입니다.

### 시나리오 3: 하이브리드 리뷰 워크플로

읽기 전용 결함 리뷰에는 Codex `review-agent`를, `@claude` 풀 리퀘스트 자동화나 로컬 변경에는 Claude Code를 사용합니다. 핸드오프 계약은 명시적입니다: `review-agent`는 파일을 수정하거나, 커밋을 만들거나, 브랜치를 푸시하거나, 댓글을 게시하거나, 위임해서는 안 됩니다; 적용 가능한 `AGENTS.md`를 읽고, 전체 diff를 검사하고, 테스트와 호출 지점을 확인해야 합니다. 수정은 별도 에이전트 단계에서 실행합니다. SVG, 벡터, 기존 아이콘 시스템 작업을 `imagegen`으로 라우팅하지 마십시오—해당 `SKILL.md`는 이런 범주를 명시적으로 제외합니다. Claude의 경우 운영 규칙은 `CLAUDE.md`에 두고 네트워크 및 도구 제한은 워크플로 YAML에서 시행하십시오. 명령 동등성을 가정하지 말고 저장소에 자체 테스트한 MCP 등록 명령을 문서화하십시오.

## 5. 프로덕션 가드레일 및 선택 플레이북

Claude Code 가드레일은 명시적입니다. Claude 작업을 `ubuntu-24.04-firewall` 밖으로 옮기지 말고, 허용 목록을 `mode: enforce`로 유지하고, `--disallowedTools`를 보존하십시오. `--permission-mode auto`는 `claude-opus-4-6` 이상에 의존하며, 그렇지 않으면 기본 권한 모드로 돌아갑니다. 게이트웨이 예시는 지원되는 프로덕션 배포가 아니며 AWS Terraform에는 VPC 및 프라이빗 서브넷 사전 요구 사항이 있습니다. 데이터 처리를 검토하십시오: README는 코드 수용 또는 거부, 대화 데이터, `/bug` 피드백 같은 사용 데이터가 수집되며 제한된 보존, 제한된 세션 접근, 피드백을 모델 학습에 사용하지 않는 정책이 적용된다고 명시합니다. 저장소 개요에는 라이선스 라벨도 표시되어 있지 않으므로 재배포 전에 `LICENSE.md`를 확인하십시오.

Codex CLI는 Apache-2.0입니다. API 키 인증은 추가 설정이 필요하고 설치 프로그램은 GitHub Releases로 폴백할 수 있습니다. `allow_managed_hooks_only = true`는 `requirements.toml`에서만 작동하며 `config.toml`에 넣으면 아무 효과가 없습니다. `SKILL.md` 제약은 샌드박스가 아니라 지침입니다: `review-agent`는 읽기 전용이라고 말하고 위임을 금지하지만 Codex 샌드박스 및 승인 설정과 함께 사용하십시오. `docs/sandbox.md`는 샌드박스 동작에 대해 보안 문서를 가리키므로 프로덕션 사용 전에 운영체제별 시행을 검증하십시오.

| 팀 프로필 | 주 선택 | 이유 | 가드레일 |
| --- | --- | --- | --- |
| 개인 개발자 | Codex CLI + ChatGPT 플랜 | 플랜 로그인, 로컬 CLI, 스킬 | API 키는 추가 설정 필요 |
| 보안 엄격 기업 | Claude Code + 게이트웨이/CI | IAM/SA 게이트웨이와 이그레스 제어 | `auto` + `--disallowedTools` 유지 |
| 하이브리드 멀티 에이전트 | 둘 다 | Claude CI; Codex 리뷰 스킬 | 읽기 전용 리뷰, 위임 금지 |
| 임베디드 SDK 팀 | Codex CLI + SDK | Rust 코어 + Python/TypeScript SDK | 설치 프로그램 릴리스 소스 고정 |

조직이 이미 AWS IAM 또는 Google Cloud 서비스 계정으로 접근을 통제하고 네트워크 허용 목록이 있는 GitHub Action 강화가 필요하면 Claude Code를 선택하십시오. ChatGPT 플랜 과금, 로컬 샌드박싱, SDK 임베딩이 우선이면 Codex CLI를 선택하십시오. Claude가 CI와 게이트웨이 정책을 처리하고 Codex가 읽기 전용 리뷰와 로컬 탐색을 처리할 때 둘 다 사용하되, MCP 등록은 공식 문서에서 별도로 검증하십시오.

## 자주 묻는 질문 (FAQ)

### Claude Code는 과금에 ChatGPT 플랜을 사용할 수 있나요?

검증된 Claude Code 저장소는 Amazon Bedrock 및 Google Cloud Agent Platform에 대한 게이트웨이 접근을 문서화하며 ChatGPT 플랜 로그인은 문서화하지 않습니다. Codex CLI는 Plus, Pro, Business, Edu 또는 Enterprise 플랜용 Sign in with ChatGPT를 명시적으로 권장하고 추가 설정이 있는 API 키를 별도로 지원합니다.

### CLAUDE.md, AGENTS.md, SKILL.md의 실무적 차이는 무엇인가요?

Claude Code는 `CLAUDE.md`를 Claude Code 및 다른 코딩 에이전트용 지침으로 사용하며, 이 저장소에서는 GitHub Actions 보안 제약도 포함합니다. Codex는 적용 가능한 `AGENTS.md` 지침을 사용하고 특화된 동작을 `SKILL.md` 파일로 패키징합니다; `review-agent`와 `imagegen` 샘플은 좁은 범위 선언과 엄격한 금지를 보여줍니다.

### Codex CLI에서 관리형 훅만 시행하려면 어떻게 하나요?

`requirements.toml`에 `allow_managed_hooks_only = true`를 설정하십시오. 그러면 사용자, 프로젝트, 세션 훅 구성은 무시하면서 requirements 및 관리 구성 계층의 관리형 훅은 계속 허용합니다. 같은 설정을 `config.toml`에 넣어도 managed-hooks-only 모드는 활성화되지 않습니다.

### 구형 모델에서 Claude Code 권한 동작이 달라지는 이유는 무엇인가요?

`--permission-mode auto`는 `claude-opus-4-6` 이상이 필요하며, 구형 모델에서는 Claude Code가 기본 권한 모드로 폴백합니다. 또한 GitHub 액션은 `--permission-mode acceptEdits`를 설정하며, 이후 `claude_args`가 `--permission-mode auto`를 전달하면 이것이 대체됩니다.

### 검증된 MCP 등록 명령은 어디에서 찾을 수 있나요?

검증된 저장소 자료 어느 것도 MCP 서버 등록 명령이나 전송 플래그를 공개하지 않습니다. 각 저장소가 연결하는 공식 문서를 진실의 원천으로 삼고 테스트한 명령과 서버 버전을 기록하십시오; 검증되지 않은 명령을 CI에 복사하지 마십시오.

### Codex review-agent 스킬은 무엇을 방지하나요?

이 스킬은 읽기 전용, 결함 우선 리뷰 스킬입니다: 파일을 수정하거나, 커밋을 만들거나, 브랜치를 푸시하거나, 리뷰 댓글을 게시하거나, 다른 에이전트에 위임해서는 안 됩니다. 적용 가능한 `AGENTS.md`를 읽고, 전체 diff를 검사하고, 관련 테스트와 호출 지점을 확인해야 합니다. `SKILL.md`는 지침이지 시행 계층이 아니므로 지침을 Codex 샌드박스 및 승인 설정과 함께 사용하십시오.

실무 핵심: 먼저 과금과 제어 평면을 선택하십시오—Claude Code는 게이트웨이 + GitHub Actions, Codex CLI는 ChatGPT 플랜 + 관리형 훅 또는 읽기 전용 스킬—그다음 팀이 실제로 실행하는 것에 맞게 지침과 확장 표면을 줄이십시오. 롤아웃 전에 각 저장소의 공식 문서를 기준으로 MCP 구문, 샌드박스 동작, 사용 데이터를 검증하십시오.

출처: https://github.com/anthropics/claude-code, https://github.com/openai/codex
