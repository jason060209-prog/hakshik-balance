---
name: Fresh Campus Balance
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#3c4a42'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#6c7a71'
  outline-variant: '#bbcabf'
  surface-tint: '#006c49'
  primary: '#006c49'
  on-primary: '#ffffff'
  primary-container: '#10b981'
  on-primary-container: '#00422b'
  inverse-primary: '#4edea3'
  secondary: '#855300'
  on-secondary: '#ffffff'
  secondary-container: '#fea619'
  on-secondary-container: '#684000'
  tertiary: '#1b6b51'
  on-tertiary: '#ffffff'
  tertiary-container: '#67b193'
  on-tertiary-container: '#00422f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#6ffbbe'
  primary-fixed-dim: '#4edea3'
  on-primary-fixed: '#002113'
  on-primary-fixed-variant: '#005236'
  secondary-fixed: '#ffddb8'
  secondary-fixed-dim: '#ffb95f'
  on-secondary-fixed: '#2a1700'
  on-secondary-fixed-variant: '#653e00'
  tertiary-fixed: '#a6f2d1'
  tertiary-fixed-dim: '#8bd6b6'
  on-tertiary-fixed: '#002116'
  on-tertiary-fixed-variant: '#00513b'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
  mint-surface: '#ECFDF5'
  amber-surface: '#FFFBEB'
  carb-blue: '#3B82F6'
  protein-coral: '#F43F5E'
  fat-amber: '#F59E0B'
  card-bg: '#FFFFFF'
  canvas-bg: '#F8FAFC'
  text-primary: '#0F172A'
  text-muted: '#64748B'
  border-subtle: '#E2E8F0'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '800'
    lineHeight: 40px
    letterSpacing: -0.03em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '700'
    lineHeight: 28px
    letterSpacing: -0.015em
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 26px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '500'
    lineHeight: 24px
    letterSpacing: -0.01em
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: 0em
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
    letterSpacing: 0em
  label-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 15px
    fontWeight: '700'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 13px
    fontWeight: '600'
    lineHeight: 18px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 14px
    letterSpacing: 0.04em
  headline-xl-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 26px
    fontWeight: '800'
    lineHeight: 34px
    letterSpacing: -0.025em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1rem
  margin: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2rem
---

## Brand & Style

The design system embodies a fresh, high-energy, and effortless lifestyle companion tailored for university students balancing tight budgets and fitness goals. The visual tone departs from clinical medical apps and rigid corporate finance tools, adopting an energetic, approachable, and encouraging personality. It celebrates smart daily micro-choices—making affordable eating feel like an empowering victory rather than a compromise.

Rooted in a contemporary Modern Mobile-First philosophy, the aesthetic pairs clean, spacious off-white canvases with vibrant mint green vitality, accented by energetic citrus yellow-oranges. Rounded card structures, tactile selection pills, and friendly typographic rhythms evoke the optimism of campus life and the effortless clarity needed for 5-second decision-making.

## Colors

The primary hue `#10B981` delivers crisp, wholesome energy reminiscent of fresh salads and revitalized focus, serving as the dominant visual anchor for positive CTAs, high-scoring nutrition tags, and primary active states. 

The secondary accent `#F59E0B` introduces culinary warmth, vitality, and appetite appeal, utilized for budget alerts, highlighted value badges, and active state emphasis. Tertiary `#065F46` provides grounded contrast for deep text on colored chips and high-priority indicators. 

For multi-macronutrient visualization:
- **Carbohydrates**: Represented by clean crisp Blue (`#3B82F6`).
- **Protein**: Emphasized with vibrant Coral (`#F43F5E`) to reflect high satiety and muscle recovery.
- **Fat/Balance**: Conveyed via Warm Amber (`#F59E0B`).

Neutral surfaces prioritize clarity: pure white cards stand out against the soft `#F8FAFC` canvas, framed by barely-there `#E2E8F0` borders to maintain an airy, clutter-free mobile viewport.

## Typography

Typography relies entirely on Plus Jakarta Sans, selected for its open counters, humanist warmth, and geometric proportions. Its friendly curves mirror the rounded visual aesthetic while providing clean legibility in tight mobile spaces such as macronutrient breakdowns and pricing pills.

Numbers and financial figures are rendered with heavier weights (`700` and `800`) with tighter tracking (`-0.02em` to `-0.03em`) to create distinct focal anchors in recommendation cards. Micro-labels such as `label-sm` employ uppercase or elevated tracking to guarantee immediate scannability on compact handheld displays.

## Layout & Spacing

Designed fundamentally for handheld usage, the layout uses a single-column fluid card stack on mobile screens (max-width 480px, centered on larger viewports). Canvas margins remain snug at `1rem` (16px) to maximize horizontal card utility and touch targets, expanding to `1.5rem` on larger tablet breakpoints.

Vertical cadence follows a disciplined 8pt rhythm:
- Micro spacing (`space-xs`, `space-sm`) governs internal badge padding and tag clusters.
- Standard spacing (`space-md`) handles card inner padding and interactive row separation.
- Macro spacing (`space-lg`, `space-xl`) isolates primary user flows, distinct card options, and bottom-sheet controls.

## Elevation & Depth

Visual hierarchy leverages soft ambient light layered with gentle, tinted diffusion. Harsh solid drop-shadows are avoided in favor of airy floating surfaces that feel clean and modern.

- **Level 0 (Flat Canvas):** `#F8FAFC` base surface.
- **Level 1 (Default Cards):** Pure white background `#FFFFFF`, accompanied by an ultra-subtle border `1px solid #E2E8F0` and an ambient shadow: `0 4px 16px -2px rgba(16, 185, 129, 0.06), 0 2px 6px -1px rgba(15, 23, 42, 0.04)`.
- **Level 2 (Interactive & Selected Cards):** Lifted card state featuring an enriched border `1.5px solid #10B981` and elevated ambient glow: `0 10px 24px -4px rgba(16, 185, 129, 0.14), 0 4px 10px -2px rgba(15, 23, 42, 0.05)`.
- **Level 3 (Modals & Sheet Popups):** Floating bottom sheets use `0 20px 40px -8px rgba(15, 23, 42, 0.16)` paired with a soft backdrop blur (`backdrop-filter: blur(8px)` with `rgba(15, 23, 42, 0.4)` scrim).

## Shapes

The design system adopts a Level 2 (`roundedness: 2`) shape language. Component corners are generously curved to evoke a soft, friendly, and non-intimidating impression. 

- Interactive buttons, form inputs, and select chips use standard `rounded-md` (0.5rem / 8px) to `rounded-lg` (1rem / 16px).
- Main menu presentation cards, alert panels, and modal containers leverage `rounded-xl` (1.5rem / 24px) to accentuate comfortable holding curves.
- Dynamic indicator badges, nutritional split markers, and pill buttons utilize fully rounded ends (`border-radius: 9999px`) to emphasize their punchy, snackable nature.

## Components

### Buttons & Action Bars
- **Primary CTA:** Full-width rounded action button (`min-height: 52px`, `border-radius: 1rem`) filled with `#10B981` and bold white typography. On active tap, applies a slight scale down (`scale(0.98)`) and transitions to an emerald glow.
- **Secondary / Refresh CTA:** White container with `1.5px solid #10B981`, `#10B981` label, and `mint-surface` on hover or press.

### Budget & Goal Selector Chips
- Segmented toggle chips laid out in uniform horizontal grids. 
- Inactive state: `#FFFFFF` surface with `#E2E8F0` border and `#64748B` typography.
- Active state: `#ECFDF5` background, `#10B981` border (`2px`), with deep `#065F46` bold typography, accompanied by a subtle emerald micro-check icon.

### Recommendation Cards
- Stacked cards with white background, `1.5rem` border radius, and `1.25rem` internal padding.
- Top row displays location pin badge and pricing indicator in bold tabular digits.
- Middle body highlights menu title (`headline-md`) alongside a custom AI match badge (e.g., "Protein 🏆").
- Bottom row features the inline macronutrient ratio pill bar.

### Nutrition Split & Macro Badges
- **Nutritional Pills:** Compact rounded-full pills (`padding: 4px 10px`) with high contrast:
  - Carbs: Background `#EFF6FF`, text `#1D4ED8`.
  - Protein: Background `#FFE4E6`, text `#BE123C`.
  - Fat: Background `#FEF3C7`, text `#B45309`.
- **Macro Balance Bar:** A segmented linear progress track (`height: 8px`, `border-radius: 9999px`) rendering proportional segments for Carbs, Protein, and Fat in an unbroken bar.

### Nutritional Report Popups & Bottom Sheets
- Anchored to the bottom viewport with `2rem` top corner radii.
- Contains an instant visual balance summary: remaining budget metric highlighted in bold amber alongside circular progress dials or stacked horizontal bars demonstrating the daily target achievement.