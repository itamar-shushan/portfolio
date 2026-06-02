# Design System
### The complete visual language of the portfolio

---

## Colors

```css
--bg:       #0a0a0a   /* page background — near black, not pure */
--surface:  #111111   /* card/row hover background */
--surface2: #161616   /* image placeholders */
--border:   #1e1e1e   /* all dividers and borders */
--text:     #e8e4dc   /* primary text — warm white, not pure */
--muted:    #555555   /* secondary text, metadata */
--muted2:   #888888   /* section labels, captions */
--accent:   #c9f240   /* lime green — use sparingly */
```

### Accent (#c9f240) is used ONLY for:
- Status dot (pulsing "open to new roles")
- Cycling hero text
- Section label `<strong>` text
- Insight card numbers
- Scroll line animation
- Project row arrow on hover
- Placeholder cross lines
- Vimeo player color param

### Never use accent for:
- Body text
- Backgrounds
- Borders (except insight card hover: `rgba(201,242,64,.25)`)

---

## Typography

### Fonts (loaded from Google Fonts)
```html
DM Serif Display — serif headings, titles, pull quotes
DM Sans (300/400/500) — all body, labels, nav, meta
```

### Scale & usage

| Element | Style |
|---------|-------|
| Hero title | `font-family:serif; font-size:clamp(52px,7vw,96px); line-height:1; font-weight:400` |
| Project hero title | `font-family:serif; font-size:clamp(44px,6vw,88px); line-height:1` |
| Section big text | `font-family:serif; font-size:clamp(26px,2.6vw,38px); line-height:1.35` |
| Pull quote | `font-family:serif; font-size:clamp(24px,3vw,44px); font-style:italic` |
| Section label | `font-size:13px; letter-spacing:.18em; color:var(--muted2); text-transform:lowercase` |
| Body text | `font-size:15px; line-height:1.8; color:var(--muted); font-weight:300` |
| Meta / caption | `font-size:12px; letter-spacing:.08em; color:var(--muted)` |
| Nav links | `font-size:13px; letter-spacing:.08em; text-transform:lowercase` |
| Role tags | `font-size:12px; letter-spacing:.08em; text-transform:lowercase` |

### Italic rule
`<em>` inside serif headings = italic + color `var(--muted)` (#555)
This creates poetic contrast: bold idea + faded qualifier.
Examples:
- "experiences *that matter*"
- "a platform where *agents do the work*"
- "already *half-solved*"

---

## Spacing

All sections use `padding: 100px 0` (proj-section) or `padding: 120px 56px` (home sections).
Max content width: `1100px` centered with `margin: 0 auto; padding: 0 56px`.
Nav padding: `28px 56px`.
Never use padding less than `40px` for section-level spacing.

---

## Section label pattern

Every section starts with a `.s-label` div:
```html
<div class="s-label reveal"><strong>.section name</strong></div>
```
- The `::before` pseudo-element adds a `32px` horizontal line
- `<strong>` makes the dot-prefixed name render in `--muted2` with slight contrast
- Always lowercase, always with a dot prefix: `.the problem`, `.my role`, `.outcomes`

---

## Grid layouts

### Two-column (intro-grid)
```css
display: grid;
grid-template-columns: 1fr 1fr;
gap: 80px;
align-items: start;
```
Left = big serif headline. Right = body text paragraphs.

### Insight cards (3-col)
```css
display: grid;
grid-template-columns: repeat(3, 1fr);
gap: 32px;
```
Each card: `padding:36px; background:var(--surface); border:1px solid var(--border); border-radius:4px`
Hover: `border-color: rgba(201,242,64,.25); transform: translateY(-4px)`

### What-changed grid (2-col)
```css
display: grid;
grid-template-columns: 1fr 1fr;
gap: 16px;
```
Each item has: `change-from` label → `change-before` text → `change-after-label` → `change-after` text

### Image layouts
- Full width: `.img-full` — `aspect-ratio:16/9` (or `21/9` for wide)
- 2-col: `.img-2col` — `grid-template-columns:1fr 1fr; gap:16px` — each `aspect-ratio:4/3`
- 3-col: `.img-3col` — `grid-template-columns:repeat(3,1fr); gap:12px` — each `aspect-ratio:3/4`

---

## Animations

### Scroll reveal
Every section element gets `class="reveal"` — starts at `opacity:0; transform:translateY(36px)`.
IntersectionObserver adds `.visible` class when element enters viewport.
Stagger delays: `.rd1` (0.1s), `.rd2` (0.2s), `.rd3` (0.3s), `.rd4` (0.4s)

### Page transitions
Dark overlay slides up (`.enter`) to cover page, then slides up again (`.exit`) to reveal new page.
Duration: 520ms in, 600ms out. Easing: `cubic-bezier(.76,0,.24,1)`

### Custom cursor
- Small dot: `10px` circle, `--accent` color
- Ring: `36px` circle, semi-transparent accent border
- Ring lags behind cursor: `rx += (mx - rx) * 0.12` each frame
- Both scale up on hover over interactive elements

### Hero cycling text
JS-driven: `translateY(-Nem)` on a flex column of spans.
Transition: `0.55s cubic-bezier(.76,0,.24,1)`
Resets silently after last item. Interval: 2200ms.

---

## Project hero pattern

Every project page hero follows this exact structure:
```html
<section class="proj-hero">
  <div class="proj-hero-bg">
    <!-- background color/gradient div -->
    <!-- optional radial glow overlay -->
    <div class="proj-hero-gradient"></div>  <!-- bottom fade to --bg -->
  </div>
  <div class="proj-scroll-cue">...</div>
  <div class="proj-hero-meta">
    <div>
      <div class="proj-hero-tag">Category · Year</div>
      <h1 class="proj-hero-title">Title<br><em>Subtitle</em></h1>
    </div>
    <div class="proj-hero-right">
      <div class="proj-stat"><strong>Value</strong>Label</div>
      ...
    </div>
  </div>
</section>
```
**Never add `display:flex` or `flex-direction:column` to `.proj-hero`** — it uses `display:grid` with `grid-template-rows:1fr auto` internally.

---

## Pull quote pattern

Full-bleed (outside `.proj-content`), between sections:
```html
<div class="pullquote reveal">
  <blockquote>"Quote text with <em>italic emphasis</em>."</blockquote>
  <cite>— attribution</cite>
</div>
```
Font: `clamp(24px,3vw,44px)` serif italic. Max-width: `800px` centered.

---

## DO / DON'T

| DO | DON'T |
|----|-------|
| Use serif for emotional/big statements | Use serif for body paragraphs |
| Keep body text `color:var(--muted)` | Use `--text` for long paragraphs |
| Use `clamp()` for all font sizes | Use fixed px for responsive text |
| Keep accent color rare | Splash accent everywhere |
| Use `border-radius:4px` for images | Use large border-radius on images |
| Use `border-radius:12px` for video embeds | |
| One pull quote per project page max | Stack multiple pull quotes |
| Short sentences in body text | Long academic paragraphs |
| Lowercase for all labels/tags | Title case for section labels |
