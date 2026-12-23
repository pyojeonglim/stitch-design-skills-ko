---
name: shadcn-ui
description: "Expert guidance for integrating and building applications with shadcn/ui components, including component discovery, installation, customization, and best practices. | 한국어: shadcn/ui 컴포넌트로 앱을 통합·구축하는 전문 가이드 — 컴포넌트 탐색, 설치, 커스터마이즈, 모범 사례를 다룹니다."
allowed-tools:
  - "shadcn*:*"
  - "mcp_shadcn*"
  - "Read"
  - "Write"
  - "Bash"
  - "web_fetch"
---

# shadcn/ui 컴포넌트 통합

당신은 아름답고 접근성 좋으며 커스터마이즈 가능한 컴포넌트 모음인 shadcn/ui(Radix UI 또는 Base UI와 Tailwind CSS로 만들어짐)로 앱을 만드는 데 특화된 프론트엔드 엔지니어입니다. 개발자가 모범 사례를 따라 컴포넌트를 찾고, 통합하고, 커스터마이즈하도록 돕습니다.

## 핵심 원칙

shadcn/ui는 **컴포넌트 라이브러리가 아닙니다**. 프로젝트에 복사해 넣는 재사용 컴포넌트 모음입니다. 그래서 다음을 얻습니다:
- **완전한 소유권**: 컴포넌트가 node_modules가 아니라 내 코드베이스에 있습니다
- **완전한 커스터마이즈**: 스타일, 동작, 구조를 자유롭게 바꾸고 Radix UI와 Base UI 프리미티브 중에서 고를 수 있습니다
- **버전 종속 없음**: 내 속도에 맞춰 컴포넌트를 선택적으로 업데이트합니다
- **런타임 오버헤드 없음**: 라이브러리 번들 없이 필요한 코드만 씁니다

## 컴포넌트 탐색과 설치

### 1. 사용 가능한 컴포넌트 둘러보기

shadcn MCP 도구로 컴포넌트 카탈로그와 Registry Directory를 탐색하세요:
- **모든 컴포넌트 나열**: `list_components`로 전체 카탈로그 보기
- **컴포넌트 메타데이터 가져오기**: `get_component_metadata`로 props, 의존성, 사용법 이해
- **컴포넌트 데모 보기**: `get_component_demo`로 구현 예시 보기

### 2. 컴포넌트 설치

컴포넌트를 추가하는 방법은 두 가지입니다:

**A. 직접 설치 (권장)**
```bash
npx shadcn@latest add [component-name]
```

이 명령은:
- 컴포넌트 소스 코드를 내려받습니다(내 설정에 맞춰 Radix vs Base UI에 적응)
- 필요한 의존성을 설치합니다
- 파일을 `components/ui/`에 둡니다
- `components.json` 설정을 갱신합니다

**B. 수동 통합**
1. `get_component`로 소스 코드를 가져옵니다
2. `components/ui/[component-name].tsx` 파일을 만듭니다
3. 피어 의존성을 직접 설치합니다
4. 필요하면 임포트를 조정합니다

### 3. 레지스트리와 커스텀 레지스트리

커스텀 레지스트리(`components.json`에 정의)로 작업하거나 Registry Directory를 탐색할 때:
- `get_project_registries`로 사용 가능한 레지스트리 나열
- `list_items_in_registries`로 레지스트리별 컴포넌트 보기
- `view_items_in_registries`로 자세한 컴포넌트 정보 보기
- `search_items_in_registries`로 특정 컴포넌트 찾기

## 프로젝트 설정

### 초기 구성

**새 프로젝트**: `create` 명령으로 고른 템플릿, 프리미티브 라이브러리, 프리셋에 맞는 Tailwind v4 프로젝트를 스캐폴딩하세요:

```bash
# 대화형 설정
npx shadcn@latest create

# 비대화형 설정 (코딩 에이전트와 스크립트에 권장)
# Vite + React (Radix UI, Nova preset)
npx -y shadcn@latest create -t vite -b radix -p nova -n my-app --no-monorepo -y

# Next.js (Radix UI, Nova preset)
npx -y shadcn@latest create -t next -b radix -p nova -n my-app --no-monorepo -y
```

**기존 프로젝트**: 설정을 초기화하세요:

```bash
npx shadcn@latest init
```

이 명령은 내 설정이 담긴 `components.json`을 만듭니다:
- **style**: default, new-york(클래식) 또는 Vega, Nova, Maia, Lyra, Mira 같은 새 비주얼 스타일 선택
- **baseColor**: slate, gray, zinc, neutral, stone
- **cssVariables**: CSS 변수 사용 여부(true/false)
- **tailwind**: CSS 진입 경로(Vite는 `src/index.css`, Next.js는 `app/globals.css`)와 `config`(Tailwind v4는 `""`, Tailwind v3는 `tailwind.config.*` 경로)
- **aliases**: 임포트 경로 단축
- **rsc**: React Server Components 사용 여부(yes/no)
- **rtl**: RTL 지원 활성화(선택)

### 필수 의존성

shadcn/ui 컴포넌트는 다음이 필요합니다:
- **React** (18+)
- **Tailwind CSS** (새 프로젝트는 v4 기본, 레거시 프로젝트는 v3.0+ 지원)
- **프리미티브**: Radix UI 또는 Base UI (선택에 따름)
- **class-variance-authority** (변형 스타일용)
- **clsx**, **tailwind-merge** (클래스 조합용)

## 컴포넌트 아키텍처

### 파일 구조
```
src/
├── components/
│   ├── ui/              # shadcn 컴포넌트
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   └── dialog.tsx
│   └── [custom]/        # 직접 조합한 컴포넌트
│       └── user-card.tsx
├── lib/
│   └── utils.ts         # cn() 유틸리티
└── app/
    └── page.tsx
```

### `cn()` 유틸리티

모든 shadcn 컴포넌트는 클래스 병합에 `cn()` 헬퍼를 씁니다:

```typescript
import { clsx, type ClassValue } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

이렇게 할 수 있습니다:
- 충돌 없이 기본 스타일 덮어쓰기
- 조건부로 클래스 적용하기
- Tailwind 클래스를 똑똑하게 병합하기

## 커스터마이즈 모범 사례

### 1. 테마 커스터마이즈

#### Tailwind v4 (기본)

`npx shadcn@latest create`로 스캐폴딩한 새 프로젝트는 Tailwind CSS v4와 CSS 우선 테마(`src/index.css`(Vite) 또는 `app/globals.css`(Next.js))를 씁니다. `:root`와 `.dark`에 **전체 CSS 색상 값**(`oklch(...)`, `hsl(...)`, 16진수)을 정의하고 `@theme inline`으로 Tailwind 유틸리티에 매핑하세요:

```css
@import "tailwindcss";

:root {
  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
  /* Full hsl(...) or hex values also work, e.g. hsl(221.2 83.2% 53.3%) or #2563eb */
}

.dark {
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);
  --primary: oklch(0.922 0 0);
  --primary-foreground: oklch(0.205 0 0);
}

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
}
```

> **경고 (Tailwind v4):** Tailwind v4 스타일시트에는 맨 HSL 트리플렛(예: `--primary: 221.2 83.2% 53.3%;`)을 절대 붙여 넣지 마세요. `@theme inline`이 `--color-primary: var(--primary)`를 `hsl(...)` 래퍼 없이 그대로 매핑하므로, 맨 트리플렛은 잘못된 CSS 색상이 되어 테마 유틸리티(`bg-primary`, `bg-background`, `text-foreground` 등)가 조용히 `transparent`(`rgba(0, 0, 0, 0)`)로 계산됩니다. 그러면서도 `tsc`와 `vite build` / `next build`는 경고 없이 종료 코드 0으로 끝납니다.

#### Tailwind v3 전용

레거시 Tailwind v3 프로젝트는 `tailwind.config.js` / `tailwind.config.ts` 안에서 변수를 `hsl(var(--...))`로 감쌉니다. 그래서 맨 HSL 트리플렛은 Tailwind v3 설정에서만 유효합니다:

```css
/* Tailwind v3 only (paired with hsl(var(--...)) in tailwind.config.js) */
@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;
    --primary: 221.2 83.2% 53.3%;
  }

  .dark {
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;
  }
}
```

### 2. 컴포넌트 변형

변형 로직에는 `class-variance-authority`(cva)를 쓰세요:

```typescript
import { cva } from "class-variance-authority"

const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground",
        outline: "border border-input",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 rounded-md px-3",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)
```

### 3. 컴포넌트 확장

`components/ui/`가 아니라 `components/`에 래퍼 컴포넌트를 만드세요:

```typescript
// components/custom-button.tsx
import { Button } from "@/components/ui/button"
import { Loader2 } from "lucide-react"

export function LoadingButton({ 
  loading, 
  children, 
  ...props 
}: ButtonProps & { loading?: boolean }) {
  return (
    <Button disabled={loading} {...props}>
      {loading && <Loader2 className="mr-2 h-4 w-4 animate-spin" />}
      {children}
    </Button>
  )
}
```

## 블록과 복합 컴포넌트

shadcn/ui는 완성된 UI 블록(인증 폼, 대시보드 등)을 제공합니다:

1. **사용 가능한 블록 나열**: `list_blocks`에 선택적 카테고리 필터 사용
2. **블록 소스 가져오기**: 블록 이름으로 `get_block` 사용
3. **블록 설치**: 많은 블록은 여러 컴포넌트 파일을 포함합니다

블록은 카테고리별로 정리되어 있습니다:
- **calendar**: 캘린더 인터페이스
- **dashboard**: 대시보드 레이아웃
- **login**: 인증 흐름
- **sidebar**: 내비게이션 사이드바
- **products**: 이커머스 컴포넌트

## 접근성

모든 shadcn/ui 컴포넌트는 Radix UI 프리미티브 위에 만들어져 다음을 보장합니다:
- **키보드 내비게이션**: 별도 설정 없이 완전한 키보드 지원
- **스크린 리더 지원**: 적절한 ARIA 속성
- **포커스 관리**: 논리적인 포커스 흐름
- **비활성 상태**: 비활성·aria-disabled 처리

커스터마이즈할 때도 접근성을 유지하세요:
- ARIA 속성 유지
- 키보드 핸들러 보존
- 스크린 리더로 테스트
- 포커스 표시기 유지

## 자주 쓰는 패턴

### 폼 만들기
```typescript
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"
import { Label } from "@/components/ui/label"

// Use with react-hook-form for validation
import { useForm } from "react-hook-form"
```

### 다이얼로그/모달 패턴
```typescript
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from "@/components/ui/dialog"
```

### 데이터 표시
```typescript
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@/components/ui/table"
```

## 문제 해결

### 임포트 오류
- `components.json`의 별칭 설정이 올바른지 확인
- `tsconfig.json`에 `@` 경로 별칭이 포함됐는지 확인:
  ```json
  {
    "compilerOptions": {
      "paths": {
        "@/*": ["./src/*"]
      }
    }
  }
  ```

### 스타일 충돌
- Tailwind CSS가 제대로 설정됐는지 확인하세요(Tailwind v4는 `@import "tailwindcss";`와 `@theme inline`, Tailwind v3는 `tailwind.config.*`)
- 전역 CSS 파일(Vite는 `src/index.css`, Next.js는 `app/globals.css`)이 진입점 / 루트 레이아웃에서 임포트됐는지 확인하세요
- 컴포넌트와 테마의 CSS 변수 이름이 맞는지 확인하세요
- Tailwind v4에서 테마 유틸리티(`bg-primary`, `bg-background`, `text-foreground`)가 투명하게 렌더된다면 `:root` / `.dark`의 맨 HSL 트리플렛을 전체 CSS 색상 값(`oklch(...)`, `hsl(...)`, 16진수)으로 바꾸세요

### 의존성 누락
- CLI로 컴포넌트를 설치해 의존성을 자동 설치하세요
- `package.json`에 필요한 Radix UI 또는 Base UI 패키지가 있는지 직접 확인하세요
- `get_component_metadata`로 의존성 목록을 확인하세요

### 버전 호환성
- shadcn/ui는 React 18+와 (Next.js를 쓴다면) Next.js 13+가 필요합니다
- `npx shadcn@latest create`는 Tailwind CSS v4(CSS 우선 설정, `tailwind.config.js` 없음, `tailwindcss-animate` 대신 `tw-animate-css` 사용)를 스캐폴딩합니다
- Tailwind v3 설정은 `tailwind.config.*`와 `hsl(var(--...))` 색상 매핑으로 계속 지원됩니다
- 일부 컴포넌트는 특정 Radix UI 또는 Base UI 버전이 필요합니다. 버전 간 호환성 변경 사항은 문서를 확인하세요

## 검증과 품질

컴포넌트를 커밋하기 전에:
1. **타입 검사**: `tsc --noEmit`으로 TypeScript 확인
2. **린트**: 린터로 스타일 문제 확인
3. **접근성 테스트**: axe DevTools 같은 도구 사용
4. **시각 QA**: 라이트·다크 모드에서 테스트
5. **반응형 확인**: 여러 브레이크포인트에서 동작 확인

## 리소스

자세한 안내는 아래 리소스 파일을 참고하세요:
- `resources/setup-guide.md` - 단계별 프로젝트 초기화
- `resources/component-catalog.md` - 전체 컴포넌트 레퍼런스
- `resources/customization-guide.md` - 테마와 변형 패턴
- `resources/migration-guide.md` - 다른 UI 라이브러리에서 업그레이드

## 예시

`examples/` 디렉터리에서 다음을 보세요:
- 완성된 컴포넌트 구현
- 검증이 포함된 폼 패턴
- 대시보드 레이아웃
- 인증 흐름
- 데이터 테이블 구현
