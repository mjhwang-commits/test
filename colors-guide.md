# 색상 시스템 가이드

이 문서는 프로젝트의 색상 시스템을 설명합니다. 모든 색상은 Figma 디자인 시안을 기반으로 합니다.

## CSS 변수 (Variables)

### Primary Colors (브랜드 색상)
- `--color-primary: #036eb8` - 메인 브랜드 컬러 (블루)
- `--color-primary-dark: #025a96` - 다크 브랜드 컬러

### Text Colors (텍스트 색상)
- `--color-text-primary: #172028` - 기본 텍스트 (다크 그레이)
- `--color-text-secondary: #737373` - 보조 텍스트 (미디엄 그레이)
- `--color-text-heading: #222222` - 제목 텍스트 (블랙)
- `--color-text-white: #ffffff` - 흰색 텍스트

### Background Colors (배경 색상)
- `--color-bg-white: #ffffff` - 흰색 배경
- `--color-bg-dark: #172028` - 다크 배경 (푸터 등)
- `--color-bg-light: #f1f5f9` - 라이트 배경 (카드, 섹션)
- `--color-bg-black: #000000` - 블랙 배경

### Border Colors (테두리 색상)
- `--color-border: #dddddd` - 기본 테두리 (라이트 그레이)
- `--color-border-primary: #036eb8` - 강조 테두리 (브랜드 컬러)

### State Colors (상태 색상)
- `--color-hover: #036eb8` - hover 상태
- `--color-active: #036eb8` - active 상태

## 유틸리티 클래스 (Utility Classes)

### 텍스트 색상
```css
.text-primary          /* #172028 - 기본 텍스트 */
.text-secondary        /* #737373 - 보조 텍스트 */
.text-heading          /* #222222 - 제목 */
.text-white-custom     /* #ffffff - 흰색 텍스트 */
```

### 배경 색상
```css
.bg-primary           /* #036eb8 - 브랜드 컬러 */
.bg-white-custom      /* #ffffff - 흰색 배경 */
.bg-dark              /* #172028 - 다크 배경 */
.bg-light             /* #f1f5f9 - 라이트 배경 */
```

### 테두리 색상
```css
.border-custom              /* #dddddd - 기본 테두리 */
.border-primary-custom      /* #036eb8 - 강조 테두리 */
```

### 상태 색상
```css
.hover-primary:hover        /* hover 시 브랜드 컬러 */
```

## 사용 예시

### HTML에서 CSS 변수 사용
```html
<!-- Tailwind 임의 값으로 CSS 변수 사용 -->
<div class="bg-[var(--color-primary)]">브랜드 색상 배경</div>
<p class="text-[var(--color-text-primary)]">기본 텍스트</p>
```

### 유틸리티 클래스 사용
```html
<div class="bg-primary">브랜드 색상 배경</div>
<p class="text-primary">기본 텍스트</p>
<div class="border border-custom">테두리</div>
```

### CSS에서 변수 사용
```css
.custom-button {
    background-color: var(--color-primary);
    color: var(--color-text-white);
    border: 1px solid var(--color-border-primary);
}

.custom-button:hover {
    background-color: var(--color-primary-dark);
}
```

## Figma 색상 매핑

| Figma 색상 스타일 | CSS 변수 | 헥사 코드 |
|------------------|----------|----------|
| Primary Blue | `--color-primary` | #036eb8 |
| Dark Text | `--color-text-primary` | #172028 |
| Gray Text | `--color-text-secondary` | #737373 |
| Heading | `--color-text-heading` | #222222 |
| Border | `--color-border` | #dddddd |
| Light Background | `--color-bg-light` | #f1f5f9 |

## 주의사항

1. **일관성 유지**: 새로운 색상을 추가할 때는 반드시 CSS 변수로 정의하고 사용하세요.
2. **하드코딩 금지**: 색상 값을 직접 입력하지 말고 변수를 사용하세요.
3. **접근성**: 텍스트와 배경 간 충분한 대비(contrast ratio)를 유지하세요.
4. **명명 규칙**: 색상 이름은 용도를 나타내도록 작성하세요 (예: `primary`, `secondary`)
