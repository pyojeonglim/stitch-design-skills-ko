---
name: stitch::generate-design
description: "Generate new screens from text prompts or images, edit existing screens with prompts and design system tokens, and generate design variants using Stitch MCP. Includes prompt enhancement pipeline, design mappings, professional UI/UX terminology, design tokens and theme system capabilities. | 한국어: 텍스트 프롬프트나 이미지로 새 화면을 생성하고, 프롬프트와 디자인 시스템 토큰으로 기존 화면을 편집하며, Stitch MCP로 디자인 변형을 생성합니다. 프롬프트 강화 파이프라인, 디자인 매핑, 전문 UI/UX 용어, 디자인 토큰과 테마 시스템 기능을 포함합니다."
allowed-tools:
  - "stitch*:*"
  - "Bash"
  - "Read"
  - "Write"
---

# 디자인 생성 (Generate Design)

텍스트 설명, 이미지, 목업으로 새 디자인 화면을 만들고, 프롬프트와 디자인 시스템 토큰으로 기존 화면을 편집하며, Stitch MCP로 디자인 변형을 생성합니다.

> [!NOTE]
> 이 스킬에 언급된 모든 도구의 MCP 도구 접두사 처리 방법은 시스템 프롬프트를 따르세요.
>
> **Stitch MCP 버전 (V2 & V1):** 사용 가능한 Stitch MCP 도구를 확인하세요:
> - **V2 (`/mcp/v2`):** `project_list`, `project_create`, `canvas_list`, `file_get`, 그리고 `conversation_send_message`를 사용합니다(새 화면 생성, 화면 편집, 변형 생성, 디자인 시스템 업데이트 등 모든 에이전트 요청에 사용). 타임아웃이 나면 **재시도하지 말고** `conversation_list` + `conversation_list_messages` 또는 `canvas_list`를 호출하세요.
> - **V1 (`/mcp/v1`):** 서버가 `project_list` / `conversation_send_message` 대신 `list_projects` / `generate_screen_from_text`를 노출한다면 각 단계에 적힌 V1 호출을 쓰세요. 타임아웃이 나면 **재시도하지 말고** [타임아웃 후 화면 복구 (V1)](#타임아웃-후-화면-복구-v1)를 따르세요.
> - **`/mcp/v2`의 레거시 V1 프로젝트:** `canvas_*`, `file_*`, `conversation_*`이 레거시(비 `DESIGN_V2`) 프로젝트라며 거부하면, 사용자에게 `https://stitch.withgoogle.com/projects/<projectId>`를 열어 Canvas로 업그레이드하거나 Canvas 프로젝트를 새로 만들라고 안내하세요.

## 🎨 프롬프트 강화 파이프라인

Stitch 생성·편집 도구를 호출하기 전에 사용자 프롬프트를 **반드시** 강화해야 합니다.

### 1. 컨텍스트 분석

- **프로젝트**: `project_list`(V1: `list_projects`)로 올바른 `projectId`를 찾으세요. 적합한 프로젝트가 없으면 `project_create`(V1: `create_project`)로 만드세요.
- **디자인 시스템**:
  - **V2**: `canvas_list`(또는 `file_list`)를 호출해 프로젝트에 `DESIGN.md` / `DESIGN_SYSTEM` 노드가 이미 있는지 확인하세요. 있으면 `contextPaths: ["DESIGN.md"]` 또는 `canvasNodeIds`에 그 노드 ID를 넣어 참조하고, 생성 프롬프트에 16진수 색상 코드나 글꼴 이름을 **중복해 적지 마세요**.
  - **V1**: `list_design_systems`로 확인하세요. 있으면 그 `assetId`를 `designSystem`으로 넘기세요. 없으면 화면을 생성하기 전에 먼저 **manage-design-system** 스킬에 위임하세요.

### 2. UI/UX 용어 다듬기

[디자인 매핑](references/design-mappings.md)을 참고해 모호한 표현을 바꾸세요.

- 모호함: "헤더를 예쁘게 만들어 줘"
- 전문적: "글래스모피즘 효과와 가운데 정렬 로고가 있는 고정 내비게이션 바"

컴포넌트 이름, 형용사 팔레트, 색상 역할, 모양 설명에는 [프롬프트 키워드](references/prompt-keywords.md)를 쓰세요.

### 3. 최종 프롬프트 구조화

강화한 프롬프트를 Stitch 형식으로 정리하세요. **레이아웃, 콘텐츠, 구조** — 여기에만 집중하고 색상·글꼴·테마 지시는 절대 넣지 마세요(이들은 프로젝트 수준에서 manage-design-system 스킬이 처리합니다).

**새 화면**: 이 템플릿을 쓰세요:

```markdown
[Overall purpose and user intent of the page]

**PLATFORM:** [Web/Mobile], [Desktop/Mobile]-first

**PAGE STRUCTURE:**
1. **Header:** [Description of navigation and branding]
2. **Hero Section:** [Headline, subtext, and primary CTA]
3. **Primary Content Area:** [Detailed component breakdown]
4. **Footer:** [Links and copyright information]
```

**편집**: 바꿀 내용을 구체적으로 적으세요:

- **위치**: "히어로 섹션의 [기본 버튼]을..."
- **시각**: "...더 진한 파란색(#004080)으로 바꾸고 은은한 그림자를 추가해 줘."
- **구조**: "기본 버튼 옆에 '더 알아보기'라는 보조 버튼을 추가해 줘."

> [!CAUTION]
> **생성** 프롬프트에는 16진수 색상 코드, 글꼴 이름, 색상 팔레트, 둥글기 값, 디자인 시스템 토큰을 절대 넣지 마세요. 이들은 manage-design-system 스킬이 프로젝트 수준에서 적용하므로 중복하면 충돌합니다. (**편집** 프롬프트에서는 정밀한 색 조정을 위해 16진수 코드를 써도 됩니다.)

### 4. AI 인사이트 제시

도구 호출 후에는 항상 `outputComponents`(텍스트 설명과 제안)를 사용자에게 보여 주세요.

프롬프트 강화 전/후 전체 예시는 [examples/enhanced-prompt.md](examples/enhanced-prompt.md)를 보세요.

--------------------------------------------------------------------------------

## 단계

### 모드 결정

사용자 요청에 따라 어떤 흐름을 쓸지 정하세요:

- 텍스트 설명으로 만들기 → **텍스트로 생성** 흐름
- 이미지·스크린샷·목업 제공 → **이미지로 생성** 흐름
- 기존 화면 수정 → **편집** 흐름
- 레이아웃/색상/콘텐츠 변형 → **변형 생성** 흐름

---

### 텍스트로 생성 흐름 (새 화면)

#### 1. 사용자 프롬프트 강화

위의 프롬프트 강화 파이프라인을 적용하세요.

#### 2. 프로젝트 식별

아직 모른다면 `project_list`(V1: `list_projects`)로 올바른 `projectId`를 찾으세요.

#### 3. 화면 생성

- **V2 (`/mcp/v2`):** 강화한 프롬프트로 `conversation_send_message`를 호출하세요(`text`에 Desktop/Mobile 같은 대상 기기 폼팩터를 포함하고, 프로젝트에 `DESIGN.md` 파일이 있으면 `contextPaths: ["DESIGN.md"]`를 넘깁니다):

```json
{
  "projectId": "...",
  "text": "[Your Enhanced Prompt]",
  "contextPaths": ["DESIGN.md"]
}
```

- **V1 (`/mcp/v1`):** 강화한 프롬프트와 (1단계에서 찾았다면) `designSystem` ID로 `generate_screen_from_text`를 호출하세요:

```json
{
  "projectId": "...",
  "prompt": "[Your Enhanced Prompt]",
  "designSystem": "assets/...",
  "deviceType": "DESKTOP"
}
```

  `outputComponents`(`design.screens[].name`)에서 새 화면 ID를 저장해 이후 모든 단계에 쓰세요. 화면이 아직 `list_screens`에 없을 수 있습니다.

#### 4. AI 피드백 제시

`responseText`(V2) 또는 `outputComponents`(V1)의 텍스트 설명과 제안을 사용자에게 보여 주세요.

#### 5. 디자인 에셋 다운로드

생성된 화면 에셋을 `.stitch/designs`에 저장하세요:

- **V2 (`/mcp/v2`):** `canvas_list`(`projectId`)로 새로 만들어진 `SCREEN` 노드와 그 `sourceUri` 경로(예: `screens/home/index.html`)를 찾은 뒤, `file_get`(`projectId`, `paths: [...]`)을 한 번에 호출하고 각 항목의 `content`를 `.stitch/designs/<slug>.html`에 쓰세요.
- **V1 (`/mcp/v1`):** `download_file`에 `name`을 `htmlCode.name`(`projects/{projectId}/files/{fileId}`)으로 지정해 `.stitch/designs/<slug>.html`을 받고, `screenshot.name`이 있으면 `download_file`을 호출해 `image`를 base64 디코드한 뒤 `.stitch/designs/<slug>.png`로 저장하세요.
- `downloadUrl`을 `curl`이나 `web_fetch`로 **직접 가져오지 마세요**. 그 URL은 자격 증명이 필요하고 원본 파일 대신 JSON 래퍼를 돌려줍니다.
- **디렉터리**: `.stitch/designs`가 있는지 확인하세요.

#### 6. 검토 및 다듬기

- 결과가 기대와 정확히 다르면 **편집** 흐름으로 이어서 필요한 부분만 조정하세요.
- 기본 레이아웃이 잘못된 경우가 아니면 처음부터 다시 생성하지 마세요.

---

### 이미지로 생성 흐름 (이미지/목업 → 디자인)

사용자가 이미지·스크린샷·디자인 목업을 주고 Stitch에서 재현해 달라고 할 때 이 흐름을 쓰세요.

#### 1. 프로젝트 식별

`project_list`(V1: `list_projects`)로 올바른 `projectId`를 찾으세요. 적합한 프로젝트가 없으면 `project_create`(V1: `create_project`)로 만드세요.

#### 2. 이미지 업로드

**upload-to-stitch** 스킬에 위임해 이미지를 프로젝트에 업로드하세요.

#### 3. 편집으로 다듬기

- **V2 (`/mcp/v2`):** `canvas_list`로 업로드한 이미지의 캔버스 노드 ID(또는 프로젝트 파일 경로)를 찾은 뒤, `canvasNodeIds: ["<uploaded-node-id>"]`와 설명 프롬프트로 `conversation_send_message`를 호출하세요:

```json
{
  "projectId": "...",
  "canvasNodeIds": ["<uploaded-node-id>"],
  "text": "[Describe what to adjust, enhance, or recreate from this mockup]"
}
```

- **V1 (`/mcp/v1`):** `list_screens`로 새로 만들어진 `screenId`를 찾은 뒤, `selectedScreenIds: ["<uploaded-screen-id>"]`와 `prompt`로 `edit_screens`를 호출하세요.

> [!TIP]
> 최상의 결과를 얻으려면 "이렇게 생기게 해 줘"라고만 하기보다 이미지 뒤의 의도를 설명하세요. 예: "이건 대시보드 목업이야 — 제대로 된 데이터 테이블, 사이드바 내비게이션, 차트 위젯으로 다시 만들어 줘."

#### 4. AI 피드백 제시

`responseText`(V2) 또는 `outputComponents`(V1)를 사용자에게 보여 주세요.

#### 5. 디자인 에셋 다운로드

`canvas_list` + `file_get`(V2) 또는 `download_file`(V1, `downloadUrl`을 `curl`·`web_fetch`로 직접 가져오지 마세요)로 생성된 화면 에셋을 `.stitch/designs`에 다운로드하세요.

- **파일명**: 화면 ID 또는 설명이 드러나는 슬러그를 쓰세요.
- **디렉터리**: `.stitch/designs`가 있는지 확인하세요.

---

### 편집 흐름 (기존 화면 수정)

#### 1. 화면 식별

- **V2 (`/mcp/v2`):** `canvas_list`(`projectId` 포함) 또는 `canvas_show`로 대상 화면의 캔버스 노드 ID를 찾으세요.
- **V1 (`/mcp/v1`):** `list_screens`(`projectId` 포함) 또는 `get_screen`(`name: "projects/{projectId}/screens/{screenId}"`)을 호출하세요.

#### 2. 편집 프롬프트 작성

프롬프트 강화 파이프라인을 적용하되 구체성에 집중하세요:

- **위치**: "히어로 섹션의 [기본 버튼] 색상을..."
- **시각**: "...더 진한 파란색(#004080)으로 바꾸고 은은한 그림자를 추가해 줘."
- **구조**: "기본 버튼 옆에 '더 알아보기'라는 보조 버튼을 추가해 줘."

#### 3. 편집 적용

- **V2 (`/mcp/v2`):** `canvasNodeIds`에 대상 화면 노드 ID를, `text`에 구체적인 편집 프롬프트를 넣어 `conversation_send_message`를 호출하세요:

```json
{
  "projectId": "...",
  "canvasNodeIds": ["<node-id>"],
  "text": "[Your targeted edit prompt]"
}
```

- **V1 (`/mcp/v1`):** `projectId`, `selectedScreenIds`, `prompt`로 `edit_screens`를 호출하세요.

> [!WARNING]
> `edit_screens`는 편집을 저장하지 않고도 성공을 보고할 수 있습니다([google-labs-code/stitch-sdk#361](https://github.com/google-labs-code/stitch-sdk/issues/361) 참고). 완료라고 사용자에게 알리기 전에 편집이 반영됐는지 항상 확인하세요(7단계). 반영되지 않았으면 한 번 재시도하고, 그래도 안 되면 Stitch 웹 UI에서 직접 편집하세요.

#### 4. AI 피드백 제시

`responseText`(V2) 또는 `outputComponents`(V1)를 사용자에게 보여 주세요.

#### 5. 디자인 에셋 다운로드

편집 후 `canvas_list` + `file_get`(V2) 또는 `download_file`(V1)로 업데이트된 화면 에셋을 `.stitch/designs`에 다운로드해, 로컬 파일이 최신 편집을 반영하도록 이전 버전을 덮어쓰세요. `downloadUrl`을 `curl`·`web_fetch`로 직접 가져오지 마세요.

- **파일명**: 화면 ID 또는 설명이 드러나는 슬러그를 쓰세요.
- **디렉터리**: `.stitch/designs`가 있는지 확인하세요.

#### 6. 프로젝트 메타데이터 업데이트

에셋을 다운로드한 뒤 `.stitch/metadata.json`을 갱신해 변경 사항(예: 바뀐 화면 제목, 편집으로 새로 생긴 화면 ID)을 반영하세요. 메타데이터 파일은 모든 화면, 기기 유형, 디자인 시스템 정보를 기록합니다. 형식은 **manage-design-system** 스킬의 `examples/metadata.json`을 보세요.

#### 7. 확인 및 반복

- 편집이 반영됐다고 가정하지 마세요. `get_screen`(V1, `name: "projects/{projectId}/screens/{screenId}"`) 또는 `canvas_show`(V2)로 화면을 다시 가져와 변경이 들어갔는지(예: 새 화면 버전 존재) 확인하세요. V1에서 `edit_screens`는 편집을 저장하지 않고 성공을 보고할 수 있습니다([google-labs-code/stitch-sdk#361](https://github.com/google-labs-code/stitch-sdk/issues/361) 참고).
- 변경이 빠져 있으면 편집을 한 번 재시도하세요. 그래도 저장되지 않으면 Stitch 웹 UI에서 편집하세요.
- 더 다듬을 게 있으면 새롭고 구체적인 프롬프트로 편집 흐름을 반복하세요.

---

### 변형 생성 흐름 (변형 탐색)

기존 화면의 대안 레이아웃, 색상 구성, 콘텐츠 변형을 탐색하고 싶을 때 이 흐름을 쓰세요.

#### 1. 화면 식별

`canvas_list`(V2) 또는 `list_screens` / `get_screen`(V1)으로 대상 화면을 식별하세요.

#### 2. 변형 생성

- **V2 (`/mcp/v2`):** `canvasNodeIds`에 대상 화면 노드 ID를 넣고 `text`에 원하는 개수, 창의 범위(`REFINE` / `EXPLORE` / `REIMAGINE`), 항목(`LAYOUT`, `COLOR_SCHEME` 등)을 적어 `conversation_send_message`를 호출하세요:

```json
{
  "projectId": "...",
  "canvasNodeIds": ["<node-id>"],
  "text": "Generate 3 balanced variations exploring layout and color scheme: [direction]"
}
```

- **V1 (`/mcp/v1`):** `projectId`, `selectedScreenIds`, `prompt`, `variantOptions`(`variantCount` 1–5, `creativeRange`: `REFINE` | `EXPLORE` | `REIMAGINE`, `aspects`: `LAYOUT`, `COLOR_SCHEME`, `IMAGES`, `TEXT_FONT`, `TEXT_CONTENT`)로 `generate_variants`를 호출하세요.

#### 3. AI 피드백 제시

`responseText`(V2) 또는 `outputComponents`(V1)를 사용자에게 보여 주세요.

#### 4. 디자인 에셋 다운로드

`canvas_list` + `file_get`(V2) 또는 `download_file`(V1)로 변형 에셋을 `.stitch/designs`에 다운로드하세요. `downloadUrl`을 `curl`·`web_fetch`로 직접 가져오지 마세요.

- **파일명**: 화면 ID 또는 설명이 드러나는 슬러그를 쓰세요.
- **디렉터리**: `.stitch/designs`가 있는지 확인하세요.

---

### 타임아웃 후 화면 복구 (V1)

`generate_screen_from_text`, `edit_screens`, `generate_variants`는 몇 분이 걸릴 수 있습니다. MCP 클라이언트가 먼저 기다리기를 멈춰도 Stitch는 보통 화면 생성을 끝냅니다. `list_screens`와 `get_project`는 Stitch 웹 UI에서 프로젝트를 열기 전까지 새 화면을 빠뜨릴 수 있으므로([google-labs-code/stitch-sdk#149](https://github.com/google-labs-code/stitch-sdk/issues/149) 참고), 빈 결과가 생성 실패를 뜻하지는 않습니다.

1. 호출을 **반복하지 마세요**. 화면이 중복 생성될 수 있습니다.
2. 화면 ID를 알고 있다면 `get_screen`을 `name: "projects/{projectId}/screens/{screenId}"`로 호출하세요. `list_screens`에 화면이 안 보여도 이 호출은 동작합니다.
3. ID를 받기 전에 타임아웃됐다면 약 3분 기다린 뒤 `list_screens`를 **한 번만** 호출해 이전에 없던 ID가 있는지 찾으세요.
4. 화면이 여전히 없으면 폴링을 멈추세요. 프로젝트를 열기 전까지 목록이 갱신되지 않을 수 있습니다. 실제 프로젝트 ID를 채운 `https://stitch.withgoogle.com/projects/<projectId>` 직접 링크를 사용자에게 주고, 열어서 로드가 끝나면 알려 달라고 요청하세요. 그다음 `list_screens`를 다시 호출하세요. 사용자에게서 화면 ID를 받을 필요는 없습니다.
5. 웹 UI에도 화면이 없다고 사용자가 확인할 때만 다시 생성하세요.

타임아웃을 피하려면 MCP 클라이언트에 설정이 있다면 Stitch 도구의 대기 시간을 최소 5분으로 두세요.

--------------------------------------------------------------------------------

## 💡 팁

- **구조적으로**: 프롬프트에서 페이지를 헤더, 히어로, 기능, 푸터로 나누세요.
- **콘텐츠 먼저**: 어떻게 보이는지보다 각 섹션에 무엇이 들었는지(텍스트, 이미지, CTA)를 설명하세요.
- **점진적 다듬기**: 전체를 다시 생성하기보다 필요한 부분만 편집하세요.
- **테마 누수 금지**: 생성 프롬프트에 16진수 코드, 글꼴 이름, 색상 역할을 절대 넣지 마세요. 시각 스타일은 디자인 시스템이 전부 처리합니다.
- **인터랙션 명시**: 시각 스타일보다 호버 상태, 애니메이션, 클릭 동작을 언급하세요.
- **편집은 한 가지씩**: 긴 변경 목록보다 한 번에 한 편집이 보통 더 낫습니다.
- **컴포넌트 용어**: "내비게이션 바", "히어로 섹션", "푸터", "카드 그리드" 같은 전문 용어를 쓰세요.
- **편집에는 정확한 색상**: 기존 화면을 편집할 때 정확한 색상 일치는 16진수 코드로 지정하세요.

## 📚 레퍼런스

- [디자인 매핑](references/design-mappings.md) — UI/UX 키워드와 분위기 설명.
- [프롬프트 키워드](references/prompt-keywords.md) — Stitch가 가장 잘 이해하는 기술 용어.
- [강화 프롬프트 예시](examples/enhanced-prompt.md) — 프롬프트 강화 전/후 비교.
