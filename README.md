# 🎨 Google Stitch 디자인을 React·앱·영상으로 — UI 디자인 생성·코드 변환·디자인 시스템 16개 스킬 (Stitch Design Skills 한국어판)

한국어 · [English](README.en.md)

> **원본 출처 (Original Repository)**: [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) (License: Apache-2.0, Copyright Google LLC) — 본 저장소는 인기 AI 스킬을 한국어 환경에서 바로 쓰기 쉽게 번역·현지화한 버전입니다.

## 3초 훅 (빠른 요약)

- **무엇인가요?** [Google Stitch](https://stitch.withgoogle.com)(구글의 AI UI 디자인 도구)용 **에이전트 스킬·플러그인 모음**(에이전트 스킬 16개, 플러그인 3개)입니다. [Agent Skills](https://agentskills.io) 오픈 표준을 따르며 Antigravity·Claude Code·Codex·Cursor·GitHub Copilot·OpenCode 같은 코딩 에이전트와 호환됩니다. 16개 스킬이 3개 플러그인(`stitch-design`·`stitch-build`·`stitch-utilities`)으로 묶여 있습니다.
- **3초 사용법:** 설치 후 에이전트에게 말로 부탁하면 됩니다 — *"모바일 앱 로그인 화면 디자인해 줘"*(→ `stitch::generate-design`), *"이 Stitch 화면을 React 컴포넌트로 바꿔 줘"*(→ `stitch::react-components`), *"Stitch 프로젝트로 워크스루 영상 만들어 줘"*(→ `remotion`), *"이 프로젝트로 DESIGN.md 만들어 줘"*(→ `design-md`).
- **3초 설치**

  ```bash
  # 어떤 에이전트에서든 (skills CLI) — 이 저장소(한국어판)
  npx skills add pyojeonglim/stitch-design-skills-ko --skill '*'

  # 플러그인 번들로 설치 (한국어판)
  npx plugins add pyojeonglim/stitch-design-skills-ko
  ```

  ```bash
  # 원본 저장소에서 설치
  npx skills add google-labs-code/stitch-skills --skill '*'
  ```

- **한국어판 안내:** `README.md`와 핵심 스킬 5개(`generate-design`·`react-components`·`remotion`·`shadcn-ui`·`enhance-prompt`)의 `SKILL.md`를 한국어로 번역했습니다. 원문은 `README.en.md`와 각 스킬 폴더의 `SKILL.en.md`에 그대로 보존했습니다. 나머지 11개 스킬의 `SKILL.md`·`resources/`·`examples/`·`scripts/`·플러그인 매니페스트는 원본 그대로(영문)입니다. 스킬 이름·도구 이름·경로·예제 코드는 원본과 동일하며, 번역으로 인한 CI 실패 메일을 막기 위해 `.github/workflows/`만 제외했습니다. 원본은 `google-labs-code/stitch-skills`(Apache-2.0)입니다.
- **꼭 먼저 준비할 것:** 대부분의 스킬이 **Stitch MCP 서버**(`https://stitch.googleapis.com/mcp`)와 Stitch API 키를 사용합니다. 아래 [사전 준비](#사전-준비)를 먼저 하세요. 디자인 시스템 문서 생성·프롬프트 다듬기처럼 Stitch MCP 없이도 쓸 수 있는 유틸리티 스킬이 일부 있습니다.

---

## 사전 준비

이 스킬들은 **Stitch MCP** 서버(`https://stitch.googleapis.com/mcp`)가 필요합니다.

1. [stitch.withgoogle.com](https://stitch.withgoogle.com)에서 **Stitch API 키를 만드세요** (**Settings → API Keys**). 또는 [Stitch MCP 설정 안내](https://stitch.withgoogle.com/docs/mcp/setup/)에서 OAuth / Google Cloud 인증 방법을 확인하세요.
2. 아래에서 내 에이전트에 맞는 **`stitch` MCP 서버 추가** 설정을 복사하세요 *(API 키는 전역/사용자 설정이나 환경 변수에 두고, 절대 git에 커밋하지 마세요)*:

<details>
<summary><strong>Antigravity</strong> — <code>~/.gemini/config/mcp_config.json</code></summary>

`~/.gemini/config/mcp_config.json`(전역)에 추가한 뒤 **Customizations → Installed → MCP Servers**(또는 CLI에서 `/mcp`)에서 확인하세요:

```json
{
  "mcpServers": {
    "stitch": {
      "serverUrl": "https://stitch.googleapis.com/mcp",
      "headers": {
        "X-Goog-Api-Key": "YOUR_STITCH_API_KEY"
      }
    }
  }
}
```

</details>

<details>
<summary><strong>Claude Code</strong> — <code>claude mcp add</code></summary>

```bash
claude mcp add --transport http stitch https://stitch.googleapis.com/mcp \
  --header "X-Goog-Api-Key: YOUR_STITCH_API_KEY" \
  --scope user
```

`claude mcp list` 또는 세션 안에서 `/mcp`로 확인하세요.

</details>

<details>
<summary><strong>Codex</strong> — <code>~/.codex/config.toml</code></summary>

셸에서 `STITCH_API_KEY`를 내보낸 뒤 `~/.codex/config.toml`에 추가하세요:

```toml
[mcp_servers.stitch]
url = "https://stitch.googleapis.com/mcp"

[mcp_servers.stitch.env_http_headers]
X-Goog-Api-Key = "STITCH_API_KEY"
```

*(또는 리터럴 키 값을 `[mcp_servers.stitch.http_headers]`에 직접 넣어도 됩니다.)*

</details>

<details>
<summary><strong>Cursor</strong> — <code>~/.cursor/mcp.json</code></summary>

`~/.cursor/mcp.json`(전역) 또는 `.cursor/mcp.json`(프로젝트, 비밀값 커밋을 피하려면 `${env:STITCH_API_KEY}` 사용)에 추가하세요:

```json
{
  "mcpServers": {
    "stitch": {
      "url": "https://stitch.googleapis.com/mcp",
      "headers": {
        "X-Goog-Api-Key": "${env:STITCH_API_KEY}"
      }
    }
  }
}
```

</details>

<details>
<summary><strong>OpenCode</strong> — <code>opencode.json</code></summary>

셸에서 `STITCH_API_KEY`를 내보낸 뒤 `~/.config/opencode/opencode.json`(전역) 또는 프로젝트 `opencode.json`에 추가하세요:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "stitch": {
      "type": "remote",
      "url": "https://stitch.googleapis.com/mcp",
      "enabled": true,
      "oauth": false,
      "headers": {
        "X-Goog-Api-Key": "{env:STITCH_API_KEY}"
      }
    }
  }
}
```

</details>

<details>
<summary><strong>VS Code / GitHub Copilot</strong> — <code>.vscode/mcp.json</code> (또는 사용자 <code>mcp.json</code>)</summary>

```json
{
  "servers": {
    "stitch": {
      "type": "http",
      "url": "https://stitch.googleapis.com/mcp",
      "headers": {
        "X-Goog-Api-Key": "${input:stitch_api_key}"
      }
    }
  },
  "inputs": [
    {
      "type": "promptString",
      "id": "stitch_api_key",
      "description": "Google Stitch API Key",
      "password": true
    }
  ]
}
```

</details>

> **문서 경로 안내:** [stitch.withgoogle.com/docs](https://stitch.withgoogle.com/docs/)의 링크가 잘못 리다이렉트되면 같은 호스트에서 대상 경로를 직접 여세요(예: `https://stitch.withgoogle.com/docs/learn/device-types/`).

## 빠른 시작

### 1. 에이전트에게 설치 부탁하기 (가장 쉬움)

코딩 에이전트(Antigravity, Claude Code, Codex, Cursor, GitHub Copilot, OpenCode 등)에 아래 프롬프트를 붙여 넣으세요:

```text
Install all Stitch Design Skills from https://github.com/google-labs-code/stitch-skills for this coding agent (globally). Read the repository's README.md and use the recommended installation method for my platform, then check whether the Stitch MCP server is configured and guide me if any setup is still needed.
```

> [!TIP]
> 이 작업공간에만 설치하려면 `(globally)`를 `(in this workspace only)`로 바꾸거나, 특정 플러그인 번들(`stitch-design`, `stitch-build`, `stitch-utilities`)만 설치해 달라고 요청하세요.

### 2. CLI로 설치

이 저장소는 16개 스킬을 3개의 스킬 전용 플러그인(`stitch-design`, `stitch-build`, `stitch-utilities`)으로 묶어 제공합니다. 내 에이전트에 맞는 크로스 플랫폼 설치 도구를 고르세요:

**방법 A — 스킬 설치 (`npx skills`, 지원 플랫폼이 가장 넓음)**  
Antigravity·Claude Code·Codex·Cursor·GitHub Copilot과 Agent Skills 호환이면 어디서든 동작합니다:

```bash
# Stitch 스킬 16개 전부 설치 (설치된 에이전트를 자동 감지)
npx skills add pyojeonglim/stitch-design-skills-ko --skill '*'

# 특정 에이전트 전역(-g) 또는 현재 작업공간( -g 생략)에 설치
npx skills add pyojeonglim/stitch-design-skills-ko --skill '*' -a <agent> -g

# 대화형 프롬프트로 원하는 스킬만 골라 설치
npx skills add pyojeonglim/stitch-design-skills-ko
```

> 원본 저장소에서 그대로 설치하려면 `pyojeonglim/stitch-design-skills-ko` 대신 `google-labs-code/stitch-skills`를 쓰세요.

**방법 B — 플러그인 번들 설치 (`npx plugins`, 사용자 스코프)**  
`stitch-design`, `stitch-build`, `stitch-utilities`를 `claude-code`, `cursor`, `codex`, `github-copilot`, `vscode`, `grok`, `kimi`의 플러그인으로 설치합니다:

```bash
# 설치된 대상 자동 감지 (사용자 스코프에 설치)
npx plugins add pyojeonglim/stitch-design-skills-ko

# 특정 클라이언트를 지정해 설치
npx plugins add pyojeonglim/stitch-design-skills-ko --target claude-code
npx plugins add pyojeonglim/stitch-design-skills-ko --target cursor
npx plugins add pyojeonglim/stitch-design-skills-ko --target codex
```

> [!IMPORTANT]
> Stitch Design Skills은 스킬끼리 의존하는 경우가 많습니다(예: `stitch::code-to-design`은 `stitch::extract-static-html`, `stitch::extract-design-md`, `stitch::upload-to-stitch`를 연달아 호출). 일부만 골라 설치한다면 필요한 의존 스킬도 함께 넣으세요.

| 플랫폼 | Skills CLI (`npx skills -a`) | Plugins CLI (`npx plugins -t`) | 네이티브 / 수동 방법 |
| :--- | :--- | :--- | :--- |
| **Antigravity** | `antigravity` / `antigravity-cli` | — | 로컬 `agy plugin install` / `plugins/` |
| **Claude Code** | `claude-code` | `claude-code` | — |
| **Codex** | `codex` | `codex` | Codex Plugin Marketplace (CLI 또는 UI) |
| **Cursor** | `cursor` | `cursor` | — |
| **GitHub Copilot / VS Code** | `github-copilot` | `github-copilot` / `vscode` | — |
| **OpenCode** | `opencode` *(이름 규칙 참고)* | — | `.opencode/skills/`에 복사 + `opencode.json` 설정 |

### 3. 플랫폼별·수동 설정

아래에서 내 플랫폼을 펼쳐 네이티브 플러그인/스킬 명령이나 플랫폼별 주의사항을 확인하세요:

<details>
<summary><strong>Antigravity</strong> — 토글 가능한 플러그인 번들 (<code>agy plugin</code> 또는 수동)</summary>

> [!NOTE]
> `npx plugins`는 아직 Antigravity를 지원하지 않습니다. 위의 `npx skills add pyojeonglim/stitch-design-skills-ko --skill '*' -a antigravity -g` 명령(CLI용은 `-a antigravity-cli`)으로 한 번에 설치하거나, 아래 세 플러그인 번들을 설치해 **Customizations → Installed** 메뉴에서 켜고 끄세요.

저장소를 클론하고 Antigravity CLI로 각 플러그인 디렉터리를 설치하세요(Antigravity 앱과 자동 동기화됩니다):

```bash
git clone https://github.com/pyojeonglim/stitch-design-skills-ko.git

agy plugin install ./stitch-design-skills-ko/plugins/stitch-design
agy plugin install ./stitch-design-skills-ko/plugins/stitch-build
agy plugin install ./stitch-design-skills-ko/plugins/stitch-utilities
```

또는 플러그인 디렉터리를 `~/.gemini/config/plugins/`(전역) 또는 `<your-project>/.agents/plugins/`(작업공간)로 복사(또는 심볼릭 링크)하세요:

```bash
mkdir -p ~/.gemini/config/plugins
cp -R stitch-design-skills-ko/plugins/stitch-design \
      stitch-design-skills-ko/plugins/stitch-build \
      stitch-design-skills-ko/plugins/stitch-utilities \
      ~/.gemini/config/plugins/
```

복사하지 않고 클론한 `plugins/` 디렉터리를 등록하려면 `~/.gemini/config/plugins.json`(전역) 또는 `.agents/plugins.json`(작업공간)에 추가하세요:

```json
{
  "entries": [
    { "path": "/absolute/path/to/stitch-design-skills-ko/plugins" }
  ]
}
```

스킬은 다음 턴에 자동으로 로드됩니다. 자세한 내용은 [Antigravity Plugins 문서](https://antigravity.google/docs/plugins)를 참고하세요.

</details>

<details>
<summary><strong>Codex</strong> — 네이티브 플러그인 마켓플레이스 (CLI 또는 UI)</summary>

`npx plugins add pyojeonglim/stitch-design-skills-ko --target codex` 외에 Codex에 Stitch Skills 마켓플레이스 자체를 등록해 `stitch-design`, `stitch-build`, `stitch-utilities` 세 플러그인을 원하는 조합으로 설치할 수 있습니다.

**CLI로:**

```bash
codex plugin marketplace add pyojeonglim/stitch-design-skills-ko --ref main \
  --sparse .agents/plugins \
  --sparse plugins/stitch-design \
  --sparse plugins/stitch-build \
  --sparse plugins/stitch-utilities
```

> [!TIP]
> `--sparse` 플래그는 선택 사항입니다 — 나열한 경로만 체크아웃해 클론을 빠르게 합니다. 빼면 저장소 전체를 받습니다.

**Codex UI로:**

**Settings → Plugin Marketplaces → Add** 메뉴로 이동해 아래 값을 입력하세요:

| 항목 | 값 |
| :--- | :--- |
| **Source** | `https://github.com/pyojeonglim/stitch-design-skills-ko` |
| **Git ref** | `main` |
| **Sparse paths** | *(선택)* `.agents/plugins`, `plugins/stitch-design`, `plugins/stitch-build`, `plugins/stitch-utilities` |

</details>

<details>
<summary><strong>OpenCode</strong> — 수동 스킬 복사 &amp; 이름 규칙 안내</summary>

OpenCode는 `npx plugins`나 Codex/Claude 마켓플레이스 레이아웃을 **쓰지 않습니다**. `npx skills ... -a opencode`는 지원되지만, **16개 스킬 중 8개는 `stitch::…` 이름을 써서** OpenCode에서는 수동으로 이름을 바꿔야 합니다.

필요한 스킬 폴더를 `.opencode/skills/`로 복사하세요(OpenCode는 `.claude/skills/`와 `.agents/skills/`도 찾습니다. [OpenCode skills 문서](https://opencode.ai/docs/skills/) 참고):

```bash
mkdir -p .opencode/skills
cp -R plugins/stitch-design/skills/generate-design .opencode/skills/generate-design
# repeat for other skills under plugins/*/skills/
```

> **이름 규칙:** OpenCode는 스킬 `name` frontmatter가 소문자 케밥 케이스이고 폴더 이름과 같아야 합니다. `stitch::…` 이름을 쓰는 스킬은 `name` 필드와 폴더 이름을 맞춰야 OpenCode가 로드합니다. `allowed-tools` 같은 추가 frontmatter는 무시됩니다.

스킬 지시문 안의 도구 이름이 OpenCode 내장 이름(`web_fetch` / `run_command` 대신 `webfetch` / `bash`)과 다를 수 있습니다. OpenCode용으로 고칠 때는 OpenCode 도구 이름을 쓰세요. OpenCode의 Stitch MCP 설정은 [사전 준비](#사전-준비)를 보세요.

</details>

CLI 옵션 전체와 감지된 대상은 `npx skills --help`, `npx plugins --help`, `npx plugins targets`로 확인하세요.

## 제공 플러그인

### 디자인 (`stitch-design`)

Stitch 안에서 디자인을 만들고·관리하고·다듬는 핵심 디자인 워크플로입니다.

| 스킬 | 설명 | 프롬프트 예시 |
|---|---|---|
| [stitch::code-to-design](plugins/stitch-design/skills/code-to-design/) | 프론트엔드 코드(React, Vue 등)를 HTML 추출 + 디자인 시스템 + 업로드를 거쳐 Stitch 디자인으로 변환 | *"`/path/to/dashboard`의 프론트엔드 코드를 'Dashboard-Migration-2026'이라는 Stitch 프로젝트에 업로드해 줘."* |
| [stitch::generate-design](plugins/stitch-design/skills/generate-design/) | 텍스트나 이미지로 새 화면을 생성하고, 기존 화면을 편집하며, 디자인 변형을 만듦 | · *"연애·데이트 아이디어 모바일 앱의 탐색 탭을 만들어 줘."*<br>· *"로그인 화면에 'Remember Me' 체크박스를 넣고 버튼 색을 파란색으로 바꿔 줘."*<br>· *"홈 화면의 다크 모드·고밀도 레이아웃 변형 3개를 만들어 줘."* |
| [stitch::manage-design-system](plugins/stitch-design/skills/manage-design-system/) | Stitch에서 디자인 시스템 관리 — DESIGN.md 업로드, 화면에 테마 적용 | *"`.stitch/DESIGN.md`의 디자인 시스템을 업로드해서 모든 화면에 적용해 줘."* |
| [stitch::extract-design-md](plugins/stitch-design/skills/extract-design-md/) | 프론트엔드 소스 코드에서 바로 종합 DESIGN.md 추출 | *"`/src`를 스캔해서 디자인 시스템을 `.stitch/DESIGN.md`로 추출해 줘."* |
| [stitch::extract-static-html](plugins/stitch-design/skills/extract-static-html/) | 실행 중인 웹 앱에서 CSS·이미지를 인라인한 자체 완결형 정적 HTML 추출 | *"`http://localhost:3000/profile`의 정적 HTML 스냅샷을 뽑아 줘."* |
| [stitch::upload-to-stitch](plugins/stitch-design/skills/upload-to-stitch/) | 로컬 에셋(이미지, 목업, HTML)을 Stitch 프로젝트에 업로드 | *"`.stitch/landing_page.html`을 Stitch 프로젝트 `projects/987654321`에 업로드해 줘."* |

---

### 빌드 (`stitch-build`)

Stitch 디자인에서 코드를 생성하고 프레임워크를 연결하며 에셋을 컴파일하는 스킬입니다.

| 스킬 | 설명 | 프롬프트 예시 |
|---|---|---|
| [stitch::react-components](plugins/stitch-build/skills/react-components/) | Stitch 화면을 자동 검증·디자인 토큰 일관성을 갖춘 React 컴포넌트 시스템으로 변환 | · *"Stitch 프로젝트 `projects/123`의 모든 화면을 React 컴포넌트로 바꿔 줘."*<br>· *"앱을 Stitch 프로젝트 `13039335308618232534`의 최신 변경에 맞춰 동기화해 줘."* |
| [stitch::react-native](plugins/stitch-build/skills/react-native/) | Stitch HTML 디자인을 StyleSheet와 플랫폼별 코드를 갖춘 프로덕션용 React Native 컴포넌트로 변환 | · *"Stitch 디자인을 테마와 내비게이션이 제대로 된 React Native 컴포넌트로 변환해 줘."*<br>· *"앱을 Stitch 프로젝트 `13039335308618232534`의 최신 변경에 맞춰 동기화해 줘."* |
| [remotion](plugins/stitch-build/skills/remotion/) | Stitch 프로젝트로 매끄러운 전환·줌 효과가 있는 워크스루 영상을 Remotion으로 생성 | *"Stitch 프로젝트 `projects/456`의 워크스루 영상을 만들어 줘."* |
| [shadcn-ui](plugins/stitch-build/skills/shadcn-ui/) | shadcn/ui 컴포넌트로 앱을 구축·통합하는 전문 가이드 | *"shadcn/ui를 설정하고 정렬·필터가 되는 데이터 테이블을 만들어 줘."* |
| [react-vite-dashboard](plugins/stitch-build/skills/react-vite-dashboard/) | Stitch 화면을 TanStack Query, DESIGN.md 토큰, Web3 읽기 패턴을 갖춘 React + Vite 대시보드로 변환 | *"이 Stitch 화면과 DESIGN.md로 DeFi 포트폴리오 대시보드를 만들어 줘."* |

---

### 유틸리티 (`stitch-utilities`)

프롬프트 강화, 디자인 명세 생성, 디자인 표준 강제를 돕는 보조 도구입니다.

| 스킬 | 설명 | 프롬프트 예시 |
|---|---|---|
| [design-md](plugins/stitch-utilities/skills/design-md/) | Stitch 프로젝트를 분석해 시맨틱 언어로 종합 DESIGN.md 파일 생성 | *"Stitch 프로젝트 `projects/123`을 분석해 DESIGN.md를 만들어 줘."* |
| [enhance-prompt](plugins/stitch-utilities/skills/enhance-prompt/) | 막연한 UI 아이디어를 UI/UX 키워드가 들어간, Stitch에 최적화된 프롬프트로 다듬음 | *"이 프롬프트를 다듬어 줘: '설정 페이지 만들어 줘'."* |
| [site-md](plugins/stitch-utilities/skills/site-md/) | 프로젝트 설명이나 사이트 요구사항을 분석해 Stitch Build Loop용 프로젝트 헌법(SITE.md)을 합성 | *"이 프로젝트 브리프를 분석해서 Stitch Build Loop용 SITE.md 헌법을 만들어 줘."* |
| [stitch-loop](plugins/stitch-utilities/skills/stitch-loop/) | 프롬프트 하나로 자동 검증이 포함된 완전한 멀티페이지 웹사이트 생성 | *"Stitch로 5페이지 포트폴리오 웹사이트를 만들어 줘."* |
| [taste-design](plugins/stitch-utilities/skills/taste-design/) | 프리미엄·안티제네릭 UI 표준을 강제하는 DESIGN.md 파일 생성 | *"엄격한 타이포그래피와 조율된 색상으로 프리미엄 DESIGN.md를 만들어 줘."* |

## 저장소 구조

```text
plugins/
├── stitch-design/          — 핵심 디자인 워크플로 플러그인
│   ├── plugin.json
│   └── skills/
│       ├── code-to-design/
│       ├── generate-design/
│       ├── manage-design-system/
│       ├── extract-design-md/
│       ├── extract-static-html/
│       └── upload-to-stitch/
├── stitch-build/           — 코드 생성 & 빌드 플러그인
│   ├── plugin.json
│   └── skills/
│       ├── react-components/    — stitch::react-components
│       ├── react-native/
│       ├── react-vite-dashboard/
│       ├── remotion/
│       └── shadcn-ui/
└── stitch-utilities/       — 디자인 유틸리티 & 보조 도구 플러그인
    ├── plugin.json
    └── skills/
        ├── design-md/
        ├── enhance-prompt/
        ├── site-md/
        ├── stitch-loop/
        └── taste-design/
```

모든 스킬은 Agent Skills 표준을 따릅니다:

```text
skills/<skill-name>/
├── SKILL.md           — 에이전트의 "미션 컨트롤"
├── scripts/           — 실행형 강제 도구 (검증 & 네트워킹)
├── resources/         — 지식 베이스 (체크리스트 & 스타일 가이드)
└── examples/          — "골드 스탠더드" 구문상 유효한 레퍼런스
```

한국어판은 위 5개 핵심 스킬 폴더에 원문 `SKILL.en.md`를 함께 두었습니다(`generate-design`, `react-components`, `remotion`, `shadcn-ui`, `enhance-prompt`).

## 새 스킬 추가하기

새 스킬은 모두 위 파일 구조를 따라 Agent Skills 오픈 표준을 구현해야 합니다.

### 새 스킬로 좋은 후보
* **검증**: Stitch HTML을 다른 UI 프레임워크로 변환하고 구문을 검증하는 스킬.
* **데이터 분리**: 정적 디자인 콘텐츠를 외부 목 데이터 파일로 바꾸는 스킬.
* **디자인 생성**: 주어진 데이터 세트로 Stitch에 새 디자인 화면을 만드는 스킬.

이 프로젝트는 Google이 공식적으로 지원하는 제품이 아닙니다. [Google 오픈소스 소프트웨어 취약점 보상 프로그램](https://bughunters.google.com/open-source-security) 대상도 아닙니다.

---

## 원본·라이선스

- **원본 저장소**: [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) — Apache License 2.0 (Copyright Google LLC). `LICENSE` 파일은 원본 그대로 유지했습니다.
- **한국어판**: [pyojeonglim/stitch-design-skills-ko](https://github.com/pyojeonglim/stitch-design-skills-ko) — 번역·현지화만 추가했으며 원저작자 표시와 라이선스는 그대로 따릅니다.
- 원문 문서: [README.en.md](README.en.md)
