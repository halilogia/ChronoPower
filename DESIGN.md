---
name: chronopower-design
version: 1.0.0
theme:
  mode: dark
  palette:
    canvas: "#070A12"
    surface: "#0F172A"
    surfaceRaised: "#131D31"
    borderSubtle: "#223049"
    primaryAccent: "#6366F1"
    secondaryAccent: "#8B5CF6"
    textMain: "#F8FAFC"
    textMuted: "#64748B"
    success: "#10B981"
    warning: "#F59E0B"
    danger: "#EF4444"
    info: "#06B6D4"
typography:
  family: "Segoe UI Variable Display, Segoe UI, sans-serif"
  mono: "Cascadia Code, Consolas, monospace"
  sizes:
    display: 50px
    title: 22px
    heading: 13px
    body: 12.5px
    caption: 11px
    micro: 9.5px
  weights:
    regular: 400
    medium: 500
    semibold: 600
    bold: 700
    extraBold: 800
  numbers: tabular-nums
spacing:
  unit: 4px
  scale: [4, 8, 12, 16, 20, 24, 32, 40]
radii:
  sm: 4px
  md: 8px
  lg: 12px
  card: 18px
  pill: 999px
---

# Design Specification — ChronoPower

## 1. Visual Atmosphere & Philosophy

ChronoPower is a **quiet instrument panel**, not a dashboard. The user opens it
for a few seconds: choose a power action, choose a time, close it. The design
must make that path obvious and then get out of the way.

- **Obsidian base, controlled light.** The canvas is near-black (`#070A12`) so
  the window recedes on a dark desktop. Elevation is expressed with slightly
  lighter surfaces and hairline borders, never with heavy shadows alone.
- **One accent per intention.** Indigo/purple (`#6366F1` → `#8B5CF6`) marks the
  primary path and selection. Emerald (`#10B981`) is reserved for wake-timer and
  healthy state. Red (`#EF4444`) is reserved for cancellation, force-close and
  the final countdown warning. Cyan (`#06B6D4`) is used only for live idle data.
- **Calm motion.** Countdown numbers update every second; everything else is
  still. Transitions are 120–180 ms opacity/background fades. No bouncing,
  no auto-playing decoration.
- **Depth without glassmorphism blur.** Cards use `#0A0F1D`–`#131D31` fills,
  1–1.5px borders and a single 16–24px indigo glow on the active task panel.
- **Density with air.** 24px window padding, 18px between sections, 12–14px
  inside cards. The UI must remain readable at the 800×700 minimum size.

## 2. Component Guidelines

### Cards & Sections
- Radius 18px, padding 18px, 1.2px gradient hairline border.
- Section headers are 11.5px bold uppercase with a 8px glowing dot: indigo for
  action, purple for timing, emerald for wake timer.
- Never nest more than two bordered surfaces; inner panels use `#0E1626` with a
  flat `#1C283E` border.

### Selection Cards (Power Action)
- 190×86px, radius 14px, 12px internal padding, icon squircle 40×40px radius 11px.
- Default: `#10182A` fill, `#202D45` border. Hover: `#17233B` / `#384C6E`.
- Selected: indigo border, gradient `#271F52 → #14112F`, 16px indigo glow,
  7px corner badge, title turns white and bold.
- Entire card is the hit target; never a separate radio button.

### Segmented Tabs
- Container: `#070C16`, radius 12px, 4px inner padding, 1px `#1C273D` border.
- Active segment: indigo→purple gradient, 12px glow, white semibold text.
- Inactive text `#94A3B8`; hover only changes the background to `#172237`.

### Primary / Secondary / Danger Buttons
- Primary: 54px height on the launch row, gradient indigo→purple, radius 14px,
  white semibold 15px, 18px indigo glow at 38% opacity.
- Secondary outline: `#131C2E` fill, `#2A3B57` border, radius 12px; hover border
  becomes indigo.
- Danger: red gradient `#EF4444 → #DC2626`, white bold, radius 12px.
- Disabled state is always opacity `0.4`; never a grey recolor.

### Chips, Sliders, Toggles
- Chips: radius 12px, 14×6px padding, 12px semibold; emerald variant only inside
  the wake-timer section.
- Slider track 6px, radius 3px; thumb 22px with a white ring and 6px core.
- Toggle: 40×22px track, 16px thumb, indigo→purple when checked, 120ms travel.

### Countdown & Status
- Timer uses `Cascadia Code`/`Consolas`, 50px, extra-bold, tabular numerals so
  digits do not shift width.
- Progress bar: 10px, radius 5px, cyan→indigo→purple fill.
- Grace period warning: `#3F1219` fill, red border, `#FCA5A5` text, centered.
- Status dot: emerald when idle, amber (`#F59E0B`) when a task is armed.

## 3. Do's & Don'ts

**Do**
- Reuse the named brushes and styles in `App.xaml`; add a token there before
  hardcoding a color anywhere else.
- Keep one visual accent per section and one primary action per screen state.
- Use tabular numerals for every clock, counter and duration.
- Keep contrast at or above 4.5:1 for body text (`#F8FAFC` or `#94A3B8` on dark).
- Verify the layout at 800×700 and at 100%/125%/150% Windows scaling.
- Prefer a border plus slight surface lift over a large blur for hierarchy.

**Don't**
- Don't introduce a second design language (Material, Fluent UI library,
  Bootstrap-like cards) into this hand-authored WPF theme.
- Don't use red for anything except destructive actions and final warnings.
- Don't animate the countdown container, glow pulsing or parallax effects.
- Don't place body text below 11px, and never below `#64748B` on `#070A12`.
- Don't use pure black `#000000` or pure white full-screen backgrounds.
- Don't exceed three type sizes inside a single card.
