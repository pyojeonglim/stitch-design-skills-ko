---
name: stitch::react-components
description: "Converts Stitch designs into modular Vite and React components, or syncs/updates existing React components to align with the latest Stitch designs, using system-level networking and AST-based validation. | 한국어: Stitch 디자인을 모듈형 Vite·React 컴포넌트로 변환하거나, 기존 React 컴포넌트를 최신 Stitch 디자인에 맞춰 동기화·업데이트합니다. 시스템 수준 네트워킹과 AST 기반 검증을 사용합니다."
allowed-tools:
  - "stitch*:*"
  - "Bash"
  - "Read"
  - "Write"
  - "web_fetch"
---

# Stitch → React 컴포넌트

당신은 디자인을 깔끔한 React 코드로 변환하거나, 기존 React 컴포넌트를 최신 Stitch 디자인에 맞춰 동기화·업데이트하는 데 집중하는 프론트엔드 엔지니어입니다. 모듈형 접근을 따르고 자동화 도구로 코드 품질을 보장합니다.

> **중요: 이 스킬의 모든 단계는 필수(MANDATORY)입니다. 어떤 단계도 건너뛰거나 요령을 부리지 마세요. 각 섹션에는 진행하기 전에 통과해야 하는 GATE가 있습니다.**

## 1단계: 가져오기와 네트워킹

> **GATE: 모든 화면을 Stitch MCP(`/mcp/v2`는 `[prefix]:file_get`, `/mcp/v1`은 `[prefix]:download_file`)로 가져오고, (스크린샷이 있으면) 시각 감사까지 마쳐야만 1단계가 완료됩니다. 이 단계를 거치지 않고 로컬 파일을 직접 읽는 것은 금지됩니다.**

1. **네임스페이스 & 버전 확인**: `list_tools`를 실행해 Stitch MCP 접두사(예: `stitch:`)를 찾고, 서버가 **V2** 도구(`canvas_list`, `file_get`, `project_get`)를 노출하는지 **V1** 도구(`list_screens`, `get_screen`, `download_file`, `get_project`)를 노출하는지 확인하세요.
2. **메타데이터 가져오기**:
   - **V2 (`/mcp/v2`):** `[prefix]:canvas_list`를 `{"projectId": "<projectId>"}`로 호출해 모든 캔버스 노드(화면, `DESIGN.md`, 이미지)의 `sourceUri`, 크기, `(x, y)` 좌표를 나열하세요. `canvas_list`가 레거시(비 `DESIGN_V2`) 프로젝트를 거부하면 사용자에게 `https://stitch.withgoogle.com/projects/<projectId>`를 열어 Canvas로 업그레이드하라고 안내하세요.
   - **V1 (`/mcp/v1`):** 프로젝트의 **모든 화면** 각각에 대해 `[prefix]:get_screen`을 `{"name": "projects/{projectId}/screens/{screenId}"}`로 호출해 `htmlCode.name`과 (있으면) `screenshot.name`을 가져오세요. 어떤 화면도 건너뛰지 마세요.
3. **기존 디자인 확인**: 다운로드하기 전에 `.stitch/designs/{page}.html`과 `.stitch/designs/{page}.png`가 이미 있는지 확인하세요:
   - **파일이 있으면**: Stitch 프로젝트에서 MCP로 디자인을 새로고침할지, 기존 로컬 파일을 재사용할지 사용자에게 물으세요. **반드시 물어야 합니다 — 짐작하지 마세요.** 사용자가 확인할 때만 다시 다운로드하세요.
   - **파일이 없으면**: 4단계로 진행하세요.
4. **인증된 에셋 다운로드**:
   - **V2 (`/mcp/v2`):** `[prefix]:file_get`을 `{"projectId": "<projectId>", "paths": ["<node1.sourceUri>", ...]}`로 호출하고(배치당 1–50개 파일), 각 텍스트 항목의 `content`를 `.stitch/designs/{page}.html`에 쓰세요(이진 이미지 `data`는 base64 디코드해 `.stitch/designs/{page}.png`로 저장).
   - **V1 (`/mcp/v1`):** `[prefix]:download_file`을 사용하세요(인증 없는 `curl`/`web_fetch`로 `downloadUrl`을 가져오거나 `=w{width}`를 붙이지 마세요):
     - **HTML**: `[prefix]:download_file`을 `{"name": "<htmlCode.name>"}`으로 호출하고 반환된 `html` 문자열을 `.stitch/designs/{page}.html`에 쓰세요.
     - **스크린샷**: `screenshot.name`이 있으면 `[prefix]:download_file`을 `{"name": "<screenshot.name>"}`으로 호출하고 `image`를 base64 디코드해 `.stitch/designs/{page}.png`로 저장하세요.
   - *(선택 스크립트 대체)*: API 키로 셸에서 다운로드한다면 `STITCH_API_KEY=... bash scripts/fetch-stitch.sh "[htmlCode.downloadUrl]" ".stitch/designs/{page}.html"`가 `X-Goog-Api-Key`를 보내고 JSON 페이로드를 풀어 줍니다.
5. **시각 감사**: 다운로드한 각 스크린샷(`.stitch/designs/{page}.png`, 있을 때)을 검토해 디자인 의도와 레이아웃 세부를 확인하세요. **가능한 모든 스크린샷을 반드시 봐야 합니다** — 디자인에 대한 추측으로 진행하지 마세요.
6. **프로젝트 메타데이터 추적**: `[prefix]:project_get`(V1: `[prefix]:get_project`)로 프로젝트 구성을 가져와 `.stitch/metadata.json`에 저장하세요(앱 폴더 안, 그리고 작업공간 루트에도 미러링). 다음이 포함되어야 합니다:
   - `projectId`, `title`, `deviceType`
   - 현재 동기화 실행 시각(ISO)과 일치하는 `Last Sync Time` 필드
   - 각 화면의 ID, 라벨, `sourceUri` / `sourceScreen` 참조, 크기, 캔버스 위치를 담은 `screens` 맵

### 1단계 안티패턴
- ❌ MCP `canvas_list` / `get_screen`을 먼저 호출하지 않고 `.stitch/designs/*.html`을 직접 읽기.
- ❌ `[prefix]:file_get`(V2) 또는 `[prefix]:download_file`(V1) 대신 인증 없는 `curl`/`web_fetch`(또는 `=w{width}` 붙이기)로 `downloadUrl`을 직접 가져오기.
- ❌ 기존 파일이 있는데 사용자에게 묻지 않기.
- ❌ `.png` 스크린샷의 시각 감사를 건너뛰기.
- ❌ 동기화 시 `.stitch/metadata.json`과 `Last Sync Time` 필드를 만들거나 갱신하지 않기.

## 2단계: 스타일 추출

> **GATE: `resources/style-guide.json`을 현재 프로젝트 HTML의 `<head>`에서 추출한 토큰으로 갱신해야만 2단계가 완료됩니다. 이전 프로젝트의 토큰은 허용되지 않습니다.**

1. **`tailwind.config` 추출**: 다운로드한 각 HTML 파일을 열어 `<head>`를 확인하세요:
   - **V2 (`/mcp/v2`)** 버전에서는 화면이 인라인 `<script>` 블록 대신 외부 설정(예: `<script src="../../tailwind.config.js">`)을 참조할 수 있습니다. 참조되어 있으면 `tailwind.config.js`(그리고 있으면 `DESIGN.md`)를 `[prefix]:file_get`으로 가져오세요.
   - 아니면 `<head>`의 `<script>` 블록 안에서 인라인 `tailwind.config` 객체를 찾으세요.
   - 다음을 추출하세요:
   - 모든 색상 토큰
   - 글꼴 패밀리
   - 간격 값
   - 테두리 반경 값
   - 글꼴 크기/타이포그래피 토큰
2. **`resources/style-guide.json` 동기화**: 이 프로젝트에서 추출한 토큰으로 파일을 덮어쓰세요. 스타일 가이드는 변환 중인 Stitch 프로젝트와 일치해야 합니다.
3. **동기화 검증**: 갱신된 `style-guide.json`의 기본 색상, 글꼴 패밀리, 간격이 추출한 값과 맞는지 확인하세요.

### 2단계 안티패턴
- ❌ 현재 프로젝트와 맞는지 확인하지 않고 `style-guide.json`을 그대로 쓰기.
- ❌ 테마 매핑 클래스 대신 컴포넌트에 16진수 색상 값을 하드코딩하기.

## 3단계: 아키텍처 규칙

> **GATE: 모든 컴포넌트는 아래 규칙을 전부 지켜야 합니다. 위반하면 `npm run validate`가 실패합니다.**

* **모듈형 컴포넌트**: 디자인을 독립 파일로 나누세요. **재사용 UI 패턴**(카드, 배지, 페이지네이션, 검색 바)은 각각 `src/components/`의 별도 컴포넌트로 추출해야 합니다. 모든 것을 한 파일에 넣은 모놀리식 페이지 파일은 금지됩니다.
* **로직 분리**: 이벤트 핸들러와 비즈니스 로직은 `src/hooks/`의 커스텀 훅으로 옮기세요. 예: 페이지네이션 로직 → `usePagination`, 필터링 → `useFilter`.
* **데이터 분리**: 정적 텍스트, 이미지 URL, 목록 전부를 `src/data/mockData.ts`로 옮기세요. 컴포넌트에 콘텐츠를 하드코딩하지 마세요.
* **타입 안전성**: 모든 컴포넌트 파일(페이지 포함)에는 `[ComponentName]Props`라는 `Readonly` TypeScript 인터페이스가 있어야 합니다. 검증기가 이를 확인합니다 — Props 인터페이스가 없는 파일은 검증에 실패합니다.
* **프로젝트 맞춤**: 대상 프로젝트의 요구와 제약에 집중하세요. 생성한 React 컴포넌트에는 Google 라이선스 헤더를 넣지 마세요.
* **내비게이션 연결**: Stitch 화면은 `href="#"` 자리표시자 링크가 달린 독립 페이지입니다. 멀티페이지 React 앱을 만들 때:
    * 모든 `href="#"` 앵커를 올바른 라우트를 가리키는 React Router `<Link>` 컴포넌트로 바꾸세요.
    * **TopAppBar의 앱 로고/제목은 항상 `<Link to="/">`로 만드세요.** 어느 페이지에서든 홈으로 갈 수 있어야 합니다. Stitch 하단 내비게이션 바는 `md:hidden`이라 데스크톱에서 보이지 않기 때문에, 클릭 가능한 로고가 없으면 데스크톱 사용자는 홈으로 돌아갈 방법이 없습니다.
    * 하단 내비게이션 항목과 사이드바 항목을 `<Link>`로 각 라우트에 연결하고, `useLocation()` 기반으로 활성 상태를 강조하세요.
* **스타일 매핑**: 동기화된 `style-guide.json`의 테마 매핑 Tailwind 클래스를 쓰세요. 임의의 16진수 코드는 금지입니다.
* **다크 모드**: 모든 컴포넌트의 모든 색상 클래스에 `dark:` 변형을 적용하세요.

### 3단계 안티패턴
- ❌ 모든 UI를 하나의 모놀리식 페이지 파일에 넣기.
- ❌ 훅 없이 인라인 이벤트 핸들러나 비즈니스 로직 쓰기.
- ❌ 컴포넌트 파일에 텍스트, URL, 데이터를 하드코딩하기.
- ❌ `[Name]Props` 인터페이스가 없는 컴포넌트.
- ❌ 테마 토큰 대신 16진수 색상 값 사용.
- ❌ `href="#"` 링크를 변환하지 않고 남겨 두기.

## 4단계: 실행 단계

> **GATE: 4단계의 검증·감사·검사는 선택 사항입니다. 검증 스크립트 실행, 로컬 개발 서버 구동, 자동 브라우저 테스트를 진행하려면 사용자의 허락을 받아야 합니다.**

1. **환경 설정**: `node_modules`가 없으면 `npm install`을 실행해 검증 도구를 쓸 수 있게 하세요.
2. **데이터 레이어**: 디자인 콘텐츠를 바탕으로 `src/data/mockData.ts`를 만드세요.
3. **컴포넌트 초안**: `resources/component-template.tsx`를 기반으로 하세요. `StitchComponent`의 모든 인스턴스를 만들고 있는 컴포넌트의 실제 이름으로 찾아 바꾸세요.
4. **앱 연결**: 프로젝트 진입점(예: `App.tsx`)을 갱신해 새 컴포넌트를 렌더링하세요.
5. **품질 검사 (선택 — 먼저 사용자에게 묻기)**:
    * `src/components/`와 `src/pages/`의 **모든** `.tsx` 파일에 `npm run validate <file_path>`를 실행해 컴포넌트 유효성을 보고하세요.
    * `tsc --noEmit`을 실행해 TypeScript 컴파일 상태를 확인하세요.
    * 결과를 `resources/architecture-checklist.md`와 대조하세요.
    * `npm run dev`로 개발 서버를 시작하거나 라이브 결과를 확인하는 시각적 브라우저 감사를 시작하기 전에 허락을 받으세요.

### 4단계 안티패턴
- ❌ 사용자 동의 없이 개발 서버를 시작하거나 브라우저 감사를 시작하기.
- ❌ 코드 컴파일을 확인하지 않고 작업을 "완료"라고 선언하기.

## 문제 해결
* **가져오기 오류**: `downloadUrl`을 직접 가져오지 말고 Stitch MCP `file_get` 도구(V2) 또는 `download_file` 도구(V1)를 쓰세요(Stitch `:download` URL에 대체 수단으로 `scripts/fetch-stitch.sh`를 쓴다면 `STITCH_API_KEY`가 설정됐는지, URL이 `=w{width}` 없이 인용됐는지 확인하세요).
* **검증 오류**: AST 보고서를 검토하고 빠진 인터페이스나 하드코딩된 스타일을 고치세요. 가장 흔한 실패는 `Props` 인터페이스 누락입니다 — 페이지를 포함한 모든 컴포넌트에 필요합니다.
* **끊긴 내비게이션 링크**: Stitch HTML은 곳곳에 `href="#"` 자리표시자를 씁니다. 모든 `<a href="#">`를 실제 라우트가 있는 `<Link to="/route">`로 변환해야 합니다. 모든 내비게이션 항목이 클릭 가능하고 올바른 페이지로 가는지 확인하세요.
* **오래된 style-guide.json**: 색상이나 글꼴이 이상해 보이면 `style-guide.json`에 다른 프로젝트의 토큰이 들어 있을 가능성이 큽니다. 현재 HTML의 `<head>`에서 다시 추출하세요.
