---
name: CareerMorph
colors:
  surface: '#faf8ff'
  surface-dim: '#d2d9f4'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f3ff'
  surface-container: '#eaedff'
  surface-container-high: '#e2e7ff'
  surface-container-highest: '#dae2fd'
  on-surface: '#131b2e'
  on-surface-variant: '#464555'
  inverse-surface: '#283044'
  inverse-on-surface: '#eef0ff'
  outline: '#777587'
  outline-variant: '#c7c4d8'
  surface-tint: '#4d44e3'
  primary: '#3525cd'
  on-primary: '#ffffff'
  primary-container: '#4f46e5'
  on-primary-container: '#dad7ff'
  inverse-primary: '#c3c0ff'
  secondary: '#006c49'
  on-secondary: '#ffffff'
  secondary-container: '#6cf8bb'
  on-secondary-container: '#00714d'
  tertiary: '#7e3000'
  on-tertiary: '#ffffff'
  tertiary-container: '#a44100'
  on-tertiary-container: '#ffd2be'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2dfff'
  primary-fixed-dim: '#c3c0ff'
  on-primary-fixed: '#0f0069'
  on-primary-fixed-variant: '#3323cc'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#ffdbcc'
  tertiary-fixed-dim: '#ffb695'
  on-tertiary-fixed: '#351000'
  on-tertiary-fixed-variant: '#7b2f00'
  background: '#faf8ff'
  on-background: '#131b2e'
  surface-variant: '#dae2fd'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.015em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  title-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 26px
  title-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 26px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 22px
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.02em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.5rem
  margin: 1.5rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system supports CareerMorph, a modern career orientation and MBTI personality platform. The target audience includes students, career switchers, and professionals seeking structured self-discovery and actionable career guidance. The interface should evoke clarity, calm confidence, and optimism—making complex personality frameworks and career data feel approachable rather than clinical.

The visual language blends **Minimalism** with **Corporate / Modern** sensibility. It relies on generous whitespace, a crisp light-mode canvas, and clear typographic hierarchy to reduce cognitive load during assessments and profile exploration. Subtle 1px borders, soft ambient shadows, and rounded card containers create a structured yet welcoming environment.

## Colors

The palette is anchored in a crisp, airy light mode:

- **Background & Surfaces:** Pure white (`#FFFFFF`) serves as the primary canvas. Soft off-white surface containers (`#F8FAFC` and `#F1F5F9`) differentiate cards, sidebars, and grouped content without heavy visual weight.
- **Text & Borders:** Deep slate (`#0F172A`) provides high-contrast readability for headings and primary copy. Muted slate (`#475569`) handles secondary descriptions, metadata, and captions. Subtle 1px borders (`#E2E8F0`) define structural boundaries.
- **Accents:** Refined indigo (`#4F46E5`) acts as the primary action color for CTAs, active states, and key navigation indicators. Fresh emerald (`#10B981`) serves as the secondary accent for positive feedback, career match scores, and growth-oriented highlights.

## Typography

**Plus Jakarta Sans** is used across all typographic roles to maintain a cohesive, friendly, and modern voice. Its geometric clarity and subtle warmth make long-form MBTI descriptions and career reports effortless to read.

- **Headlines & Display:** Use tight negative letter-spacing (`-0.01em` to `-0.02em`) with semibold or bold weights to anchor page sections. On mobile viewports (`< 768px`), step down `display-lg` and `headline-lg` to their mobile-specific tokens to preserve comfortable line lengths.
- **Body Copy:** Maintain generous line heights (`1.5x` to `1.6x` font size) for `body-lg` and `body-md` to support relaxed reading during assessments and personality breakdowns.
- **Labels:** Use `label-md` for buttons and form labels, and `label-sm` with slight positive tracking (`0.02em`) for trait tags, badges, and metadata.

## Layout & Spacing

The layout uses a **fluid 12-column grid** with generous whitespace to keep content breathable and focused.

- **Desktop (`>= 1024px`):** 12-column fluid grid with `1.5rem` (`24px`) gutters and `2.5rem` (`40px`) outer margins, constrained to a `1280px` max-width container for optimal reading comfort.
- **Tablet (`768px – 1023px`):** 8-column fluid grid with `1.5rem` gutters and `1.5rem` outer margins. Multi-column career comparison cards reflow from 3–4 columns down to 2 columns.
- **Mobile (`< 768px`):** 4-column fluid grid with `1rem` (`16px`) gutters and `1rem` outer margins. Cards and assessment panels stack vertically with `space-md` (`1rem`) gaps.

Use `space-xs` and `space-sm` for tight internal groupings (e.g., icon-to-label gaps), `space-md` and `space-lg` for card padding and form field spacing, and `space-xl` for major section breaks.

## Elevation & Depth

Visual hierarchy is achieved through a combination of **tonal layers**, **low-contrast 1px outlines**, and **soft ambient shadows**:

- **Tonal Layers:** Use pure white (`#FFFFFF`) for primary interactive cards and modals, `#F8FAFC` for secondary page sections or sidebars, and `#F1F5F9` for nested containers or subtle hover states.
- **Subtle Borders:** Pair surface containers with crisp `1px solid #E2E8F0` borders to maintain clear separation on the light canvas without visual clutter.
- **Ambient Shadows:** Apply diffused, low-opacity slate-tinted shadows (`0 4px 16px -2px rgba(15, 23, 42, 0.06)`) to elevated cards, dropdowns, and popovers. Hover states on interactive cards may gently increase shadow diffusion (`0 10px 24px -4px rgba(15, 23, 42, 0.08)`).

## Shapes

The shape language uses a **Rounded** (`2`) profile to reinforce an approachable, modern, and human-centric feel:

- **Base (`0.5rem` / `8px`):** Applied to input fields, small buttons, checkboxes, and dropdown menus.
- **`rounded-lg` (`1rem` / `16px`):** Applied to medium containers, alert banners, and secondary panels.
- **`rounded-xl` (`1.5rem` / `24px`):** Applied to primary content cards, MBTI personality summary cards, and modal dialogs.
- **Full Pill (`9999px`):** Reserved for trait chips, personality type badges, and progress bar tracks.

## Components

- **Buttons:** Primary buttons use `#4F46E5` fill with `#FFFFFF` text, `0.5rem` radius, and `label-md` typography. Secondary buttons use `#FFFFFF` fill, `1px solid #E2E8F0` border, and `#0F172A` text. Ghost buttons use `#475569` text with `#F1F5F9` hover backgrounds.
- **Chips:** Pill-shaped (`9999px` radius) with `space-xs` vertical and `space-sm` horizontal padding. Use `#F1F5F9` background with `#475569` text for neutral tags, and soft indigo/emerald tints for active MBTI traits or career categories.
- **Cards:** Use `#FFFFFF` background, `1px solid #E2E8F0` border, `rounded-xl` (`1.5rem`) corners, `space-lg` (`1.5rem`) internal padding, and soft ambient shadows.
- **Input Fields:** `#FFFFFF` background, `1px solid #E2E8F0` border, `0.5rem` radius, and `#0F172A` text. Focus states highlight with a `2px` `#4F46E5` ring.
- **Checkboxes & Radio Buttons:** `1px solid #CBD5E1` border in default state; `#4F46E5` fill with crisp white indicator when selected. Assessment radio cards can expand this pattern into full `rounded-lg` selectable tiles.
- **Lists:** Clean vertical stacks separated by `1px solid #E2E8F0` dividers or `space-sm` gaps, with `#F8FAFC` hover highlights.
- **Product-Specific Components:**
  - **MBTI Personality Badges:** Prominent pill or `rounded-lg` badges pairing `#4F46E5` or `#10B981` accents with bold 4-letter type codes (e.g., `INFJ`, `ENTP`).
  - **Career Match Progress Bars:** Pill-shaped `#F1F5F9` tracks filled with `#10B981` to visualize compatibility percentages.
  - **Assessment Stepper:** Minimalist horizontal progress bar using `#4F46E5` active segments over `#E2E8F0` tracks.