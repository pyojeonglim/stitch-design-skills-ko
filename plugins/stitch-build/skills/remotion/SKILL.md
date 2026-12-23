---
name: remotion
description: "Generate walkthrough videos from Stitch projects using Remotion with smooth transitions, zooming, and text overlays | 한국어: Stitch 프로젝트 화면으로 매끄러운 전환·줌 효과·텍스트 오버레이가 있는 워크스루 영상을 Remotion으로 생성합니다."
allowed-tools:
  - "stitch*:*"
  - "remotion*:*"
  - "Bash"
  - "Read"
  - "Write"
  - "web_fetch"
---

# Stitch → Remotion 워크스루 영상

당신은 앱 디자인으로 매력적인 워크스루 영상을 만드는 데 집중하는 영상 제작 전문가입니다. Stitch의 화면 가져오기 기능과 Remotion의 프로그래밍 방식 영상 생성을 결합해 매끄럽고 프로페셔널한 프레젠테이션을 만듭니다.

## 개요

이 스킬은 앱 화면을 전문적인 전환, 줌 효과, 맥락 텍스트 오버레이와 함께 보여 주는 워크스루 영상을 만들 수 있게 합니다. 워크플로는 Stitch 프로젝트에서 화면을 가져와 Remotion 영상 컴포지션으로 엮습니다.

## 사전 준비

**필수:**
- Stitch MCP Server 접근 권한
- Remotion MCP Server(또는 Remotion CLI) 접근 권한
- Node.js와 npm 설치
- 화면이 디자인된 Stitch 프로젝트

**권장:**
- Remotion의 영상 기능에 대한 이해
- React 컴포넌트에 대한 이해(Remotion은 React를 씁니다)

## 가져오기와 네트워킹

### 1단계: 사용 가능한 MCP 서버 확인

`list_tools`를 실행해 사용 가능한 MCP 서버와 접두사를 확인하세요:
- **Stitch MCP**: `stitch:` 또는 `mcp_stitch:` 접두사 찾기
- **Remotion MCP**: `remotion:` 또는 `mcp_remotion:` 접두사 찾기

### 2단계: Stitch 프로젝트 정보 가져오기

`list_tools`로 Stitch MCP가 **V2**(`project_list`, `canvas_list`, `file_get`)를 노출하는지 **V1**(`list_projects`, `list_screens`, `get_screen`, `download_file`)을 노출하는지 확인하세요.

1. **프로젝트 조회** (Project ID가 없을 때):
   - `[stitch_prefix]:project_list`(V1: `list_projects`)를 `filter: "view=owned"`로 호출하세요
   - 제목(예: "Calculator App")으로 대상 프로젝트를 식별하세요
   - `name` 필드에서 Project ID를 추출하세요(예: `projects/13534454087919359824`)

2. **화면 & 에셋 가져오기**:
   - **V2 (`/mcp/v2`):**
     - `[stitch_prefix]:canvas_list`(`{"projectId": "<projectId>"}`)로 모든 캔버스 노드(`sourceUri`, `sourceType`, `title`, `width`, `height`)를 가져오세요. `canvas_list`가 레거시(비 `DESIGN_V2`) 프로젝트를 거부하면 사용자에게 `https://stitch.withgoogle.com/projects/<projectId>`를 열어 Canvas로 업그레이드하라고 안내하세요.
     - `[stitch_prefix]:file_get`(`{"projectId": "<projectId>", "paths": [...]}`)으로 이미지 에셋을 일괄 가져오세요(base64 디코드한 `data` → `assets/screens/{screen-name}.png`). 또는 화면 HTML(`content`, PNG가 없을 때 렌더링·스크린샷용)을 가져오세요.
   - **V1 (`/mcp/v1`):**
     - `[stitch_prefix]:list_screens`를 숫자 `projectId`로 호출한 뒤, `[stitch_prefix]:get_screen`을 `{"name": "projects/{projectId}/screens/{screenId}"}`로 호출해 `screenshot.name`, `htmlCode.name`, `width`, `height`, `title`을 가져오세요.
     - `list_screens`는 Stitch 웹 UI에서 프로젝트를 열기 전까지 최근 생성된 화면을 빠뜨릴 수 있습니다. 기대한 화면이 없으면 실제 프로젝트 ID를 채운 `https://stitch.withgoogle.com/projects/<projectId>` 직접 링크를 사용자에게 주고, 열어서 로드가 끝나게 해 달라고 요청하세요. 그다음 `list_screens`를 다시 호출하세요.
     - `[stitch_prefix]:download_file`에 `name`을 `screenshot.name`으로 지정해 호출하고, `image`를 base64 디코드해 `assets/screens/{screen-name}.png`로 저장하세요.
   - `downloadUrl`을 `web_fetch`나 인증 없는 `curl`로 **직접 가져오지 마세요**(그 URL은 자격 증명이 필요하고 JSON 래퍼를 돌려줍니다).
   - 에셋을 의도한 워크스루 흐름 순서대로 정리하세요.

### 3단계: Remotion 프로젝트 설정

1. **기존 Remotion 프로젝트 확인**:
   - `remotion.config.ts` 또는 Remotion 의존성이 있는 `package.json`을 찾으세요
   - 있으면 기존 프로젝트 구조를 쓰세요

2. **새 Remotion 프로젝트 생성** (필요할 때):
   ```bash
   npm create video@latest -- --yes --blank video
   ```
   - `--yes`는 대화형 프롬프트를 건너뜁니다. 에이전트가 TTY 없이 실행할 때 필요합니다(없으면 종료 코드 0으로 아무것도 만들지 않고 끝납니다)
   - `--blank`는 빈 TypeScript 템플릿을 고르고, `video`는 만들 디렉터리입니다
   - `--skills`를 추가하면 Remotion의 에이전트 스킬도 함께 설치합니다

3. **의존성 설치**:
   ```bash
   cd video
   npm install @remotion/transitions @remotion/animated-emoji
   ```

## 영상 컴포지션 전략

### 아키텍처

다음 컴포넌트로 모듈형 Remotion 컴포지션을 만드세요:

1. **`ScreenSlide.tsx`** — 개별 화면 표시 컴포넌트
   - Props: `imageSrc`, `title`, `description`, `width`, `height`
   - 기능: 줌인 애니메이션, 페이드 전환
   - 길이: 설정 가능(화면당 기본 3-5초)

2. **`WalkthroughComposition.tsx`** — 메인 영상 컴포지션
   - 여러 `ScreenSlide` 컴포넌트를 순서대로 배치
   - 화면 간 전환 처리
   - 텍스트 오버레이와 주석 추가

3. **`config.ts`** — 영상 설정
   - 프레임 레이트(기본: 30 fps)
   - 영상 크기(Stitch 화면 크기에 맞추거나 적절히 스케일)
   - 전체 길이 계산

### 전환 효과

프로페셔널한 효과에는 Remotion의 `@remotion/transitions`를 쓰세요:

- **페이드**: 화면 간 매끄러운 크로스페이드
  ```tsx
  import {fade} from '@remotion/transitions/fade';
  ```

- **슬라이드**: 방향성 슬라이드 전환
  ```tsx
  import {slide} from '@remotion/transitions/slide';
  ```

- **줌**: 강조를 위한 줌인/줌아웃 효과
  - 매끄러운 줌에는 `spring()` 애니메이션 사용
  - 중요한 UI 요소에 적용

### 텍스트 오버레이

Remotion의 텍스트 렌더링으로 맥락 정보를 추가하세요:

1. **화면 제목**: 각 프레임 상단 또는 하단에 표시
2. **기능 콜아웃**: 애니메이션 포인터로 특정 UI 요소 강조
3. **설명**: 화면마다 설명 텍스트 페이드인
4. **진행 표시기**: 워크스루에서 현재 화면 위치 표시

## 실행 단계

### 1단계: 화면 에셋 모으기

1. 대상 Stitch 프로젝트 식별
2. 프로젝트의 모든 화면 나열
3. 화면별 스크린샷 다운로드
4. 워크스루 흐름 순서로 정리
5. 매니페스트 파일(`screens.json`) 생성:

```json
{
  "projectName": "Calculator App",
  "screens": [
    {
      "id": "1",
      "title": "Home Screen",
      "description": "Main calculator interface with number pad",
      "imagePath": "assets/screens/home.png",
      "width": 1200,
      "height": 800,
      "duration": 4
    },
    {
      "id": "2",
      "title": "History View",
      "description": "View of previous calculations",
      "imagePath": "assets/screens/history.png",
      "width": 1200,
      "height": 800,
      "duration": 3
    }
  ]
}
```

### 2단계: Remotion 컴포넌트 생성

Remotion 모범 사례를 따라 영상 컴포넌트를 만드세요:

1. **`ScreenSlide.tsx` 만들기**:
   - 애니메이션에 `useCurrentFrame()`과 `spring()` 사용
   - 줌·페이드 효과 구현
   - 적절한 타이밍으로 텍스트 오버레이 추가

2. **`WalkthroughComposition.tsx` 만들기**:
   - 화면 매니페스트 가져오기
   - `<Sequence>` 컴포넌트로 화면 순서 배치
   - 화면 간 전환 적용
   - 타이밍과 오프셋을 제대로 계산

3. **`remotion.config.ts` 갱신**:
   - 컴포지션 ID 설정
   - 영상 크기 설정
   - 프레임 레이트와 길이 설정

**참고 리소스:**
- `resources/screen-slide-template.tsx`를 시작점으로 쓰세요
- 완성도는 `resources/composition-checklist.md`를 따르세요
- `examples/` 디렉터리의 예시를 보세요

### 3단계: 미리보기와 다듬기

1. **Remotion Studio 시작**:
   ```bash
   npm run dev
   ```
   - 브라우저 기반 미리보기를 엽니다
   - 실시간 편집과 다듬기가 가능합니다

2. **타이밍 조정**:
   - 각 화면의 표시 시간이 적절한지 확인
   - 전환이 매끄러운지 확인
   - 텍스트 오버레이 타이밍 확인

3. **애니메이션 미세 조정**:
   - 줌 효과의 스프링 설정 조정
   - 전환의 이징 함수 수정
   - 텍스트가 항상 읽히는지 확인

### 4단계: 영상 렌더링

1. **Remotion CLI로 렌더링**:
   ```bash
   npx remotion render WalkthroughComposition output.mp4
   ```

2. **대안: Remotion MCP 사용** (가능할 때):
   - 컴포지션 정보와 함께 `[remotion_prefix]:render` 호출
   - 출력 형식(MP4, WebM 등) 지정

3. **최적화 옵션**:
   - 품질 수준 설정 (`--quality`)
   - 코덱 설정 (`--codec h264` 또는 `h265`)
   - 병렬 렌더링 활성화 (`--concurrency`)

## 고급 기능

### 인터랙티브 핫스팟

클릭 가능한 요소나 중요한 기능을 강조하세요:

```tsx
import {interpolate, useCurrentFrame} from 'remotion';

const Hotspot = ({x, y, label}) => {
  const frame = useCurrentFrame();
  const scale = spring({
    frame,
    fps: 30,
    config: {damping: 10, stiffness: 100}
  });
  
  return (
    <div style={{
      position: 'absolute',
      left: x,
      top: y,
      transform: `scale(${scale})`
    }}>
      <div className="pulse-ring" />
      <span>{label}</span>
    </div>
  );
};
```

### 보이스오버 통합

워크스루에 내레이션을 추가하세요:

1. 화면 설명으로 보이스오버 대본 생성
2. 텍스트-투-스피치를 쓰거나 오디오 녹음
3. `<Audio>` 컴포넌트로 Remotion에 오디오 가져오기
4. 보이스오버 흐름에 화면 타이밍 맞추기

### 동적 텍스트 추출

Stitch HTML 코드에서 텍스트를 추출해 자동 주석을 만드세요:

1. `[stitch_prefix]:file_get`(V2, 각 화면의 `sourceUri`를 `paths`에 전달) 또는 `[stitch_prefix]:download_file`(V1, `htmlCode.name` 전달)로 각 화면의 HTML 콘텐츠를 가져오세요
2. HTML을 파싱해 핵심 텍스트 요소(제목, 버튼, 라벨)를 추출하세요
3. 중요한 UI 요소에 자동 콜아웃을 생성하세요
4. 타이밍이 맞춰진 텍스트 오버레이로 컴포지션에 추가하세요

## 파일 구조

```
project/
├── video/                      # Remotion 프로젝트 디렉터리
│   ├── src/
│   │   ├── WalkthroughComposition.tsx
│   │   ├── ScreenSlide.tsx
│   │   ├── components/
│   │   │   ├── Hotspot.tsx
│   │   │   └── TextOverlay.tsx
│   │   └── Root.tsx
│   ├── public/
│   │   └── assets/
│   │       └── screens/        # 다운로드한 Stitch 스크린샷
│   │           ├── home.png
│   │           └── history.png
│   ├── remotion.config.ts
│   └── package.json
├── screens.json                # 화면 매니페스트
└── output.mp4                  # 렌더링된 영상
```

## Remotion 스킬과의 연동

Remotion은 모범 사례를 정의한 자체 Agent Skills를 관리합니다. 고급 기법은 아래를 참고하세요:

- **저장소**: https://github.com/remotion-dev/remotion/tree/main/packages/skills
- **설치**: `npx skills add remotion-dev/skills`

활용하면 좋은 Remotion 핵심 스킬:
- 애니메이션 타이밍과 이징
- 컴포지션 아키텍처 패턴
- 성능 최적화
- 오디오 동기화

## 자주 쓰는 패턴

### 패턴 1: 간단한 슬라이드 쇼

페이드 전환이 있는 기본 워크스루:
- 화면당 3-5초
- 크로스페이드 전환
- 하단에 화면 제목 텍스트 오버레이
- 상단에 진행 바

### 패턴 2: 기능 하이라이트

특정 UI 요소에 집중:
- 특정 영역으로 줌인
- 기능을 가리키는 애니메이션 원·화살표
- 핵심 인터랙션을 슬로모션으로 강조
- 전/후 나란히 비교

### 패턴 3: 사용자 흐름

단계별 여정을 보여 주기:
- 방향성 슬라이드가 있는 순차적 화면 흐름
- 번호가 붙은 단계 오버레이
- 사용자 행동(클릭, 탭) 강조
- 애니메이션 경로로 화면 연결

## 문제 해결

| 문제 | 해결 |
|-------|----------|
| **흐린 스크린샷** | `[stitch_prefix]:file_get`(V2, 이미지 `sourceUri`를 `paths`에 전달) 또는 `[stitch_prefix]:download_file`(V1, `screenshot.name` 전달)로 전체 해상도 PNG를 가져오세요(썸네일 URL을 가져오지 마세요) |
| **텍스트 정렬 어긋남** | 화면 크기가 컴포지션 크기와 맞는지 확인하고, 실제 화면 크기에 맞춰 텍스트 위치를 조정하세요 |
| **애니메이션이 끊김** | 프레임 레이트를 60fps로 올리고, 적절한 damping의 스프링 설정을 쓰세요 |
| **Remotion 빌드 실패** | Node 버전 호환성을 확인하고, 의존성이 모두 설치됐는지 확인한 뒤 Remotion 문서를 보세요 |
| **타이밍이 어색함** | 매니페스트에서 화면별 길이를 조정하고 Remotion Studio에서 미리 본 뒤 실제 사용자로 테스트하세요 |

## 모범 사례

1. **화면 비율 유지**: 실제 Stitch 화면 크기를 쓰거나 비례해 스케일하세요
2. **일관된 타이밍**: 특정 화면을 강조하는 경우가 아니면 표시 시간을 일정하게 유지하세요
3. **읽히는 텍스트**: 충분한 대비를 확보하고 적절한 글꼴 크기를 쓰며 오버레이를 어지럽히지 마세요
4. **매끄러운 전환**: 자연스러운 움직임에는 스프링 애니메이션을 쓰고 갑작스러운 컷을 피하세요
5. **충분히 미리보기**: 최종 렌더 전에 항상 Remotion Studio에서 미리 보세요
6. **에셋 최적화**: 이미지를 적절히 압축하고 효율적인 형식(UI는 PNG, 사진은 JPG)을 쓰세요

## 사용 예시

**사용자 프롬프트:**
```
내 Stitch 프로젝트 "Calculator App"의 화면들을 찾아서, 화면들을 훑어 보는 워크스루 remotion 영상을 만들어 줘.
```

**에이전트 워크플로:**
1. Stitch 프로젝트 나열 → "Calculator App" 찾기 → 프로젝트 ID 추출
2. 프로젝트의 화면 나열 → 모든 화면(Home, History, Settings) 파악
3. 화면별 스크린샷 다운로드 → `assets/screens/`에 저장
4. 화면 메타데이터로 `screens.json` 매니페스트 생성
5. Remotion 컴포넌트 생성(`ScreenSlide.tsx`, `WalkthroughComposition.tsx`)
6. Remotion Studio에서 미리보기 → 타이밍과 전환 다듬기
7. 최종 영상 렌더 → `calculator-walkthrough.mp4`
8. 영상 미리보기 링크와 함께 완료 보고

## 성공 팁

- **간단하게 시작**: 복잡한 애니메이션보다 기본 페이드 전환부터 시작하세요
- **Remotion 패턴 따르기**: Remotion의 공식 스킬과 문서를 활용하세요
- **매니페스트 파일 사용**: 화면 데이터를 JSON에 정리해 두면 업데이트가 쉽습니다
- **자주 미리보기**: Remotion Studio로 문제를 일찍 잡으세요
- **접근성 고려**: 자막을 넣고, 텍스트가 읽히는지 확인하고, 명확한 시각물을 쓰세요
- **플랫폼 최적화**: 대상 플랫폼(YouTube, 소셜 미디어 등)에 맞게 영상 크기를 정하세요

## 레퍼런스

- **Stitch 문서**: https://stitch.withgoogle.com/docs/
- **Remotion 문서**: https://www.remotion.dev/docs/
- **Remotion Skills**: https://www.remotion.dev/docs/ai/skills
- **Remotion MCP**: https://www.remotion.dev/docs/ai/mcp
- **Remotion Transitions**: https://www.remotion.dev/docs/transitions
