# Architecture
### How the single-file SPA works

---

## Overview

Everything lives in `index.html`. No framework, no build step, no dependencies.
The site has two major parts:

```
1. #intro     — scroll-driven cinematic opener
2. #portfolio — the actual portfolio (hidden until intro completes)
```

---

## The intro sequence

`#intro` is `600vh` tall. Inside it is `#intro-sticky` which is `position:sticky; height:100vh`.
As the user scrolls through the 600vh, the sticky container stays in place and JS drives the scene transitions.

### 5 scenes

| ID | Content | Timing (scroll fraction) |
|----|---------|--------------------------|
| #s1 | "Hey welcome / I'm Itamar. I design things that matter." | 0.0 → 0.2 |
| #s2 | Photo + name + role + open-to-work badge | 0.2 → 0.4 |
| #s3 | 4 lines of about text, revealed line by line | 0.4 → 0.6 |
| #s4 | Stats: 9+ years · 5 designers · ∞ problems | 0.6 → 0.8 |
| #s5 | "here's my work." | 0.8 → 1.0 |

### Scene 1 special behaviour
`#s1` starts visible on page load (CSS opacity:1).
Its children animate in via CSS keyframes at 1.5s/1.65s/1.95s delays.
The scroll engine protects it: `if(id==='s1') opacity = Math.max(opacity, frac < fadeOut ? 1 : opacity)`

### Intro → portfolio transition
When `frac > 0.96`:
1. `#intro-curtain` slides up (covers everything)
2. `#intro` hides (`display:none`)
3. `#portfolio` fades in (`.revealed` class)
4. `nav` fades in (`.show` class)
5. Scroll resets to 0
6. `initPortfolio()` runs (text cycle, reveal observer, project events)

---

## Page navigation

All navigation goes through `navigateTo(type, arg)`:

```js
navigateTo('home')           // → home page
navigateTo('home', '#about') // → home + scroll to #about
navigateTo('project', 0)     // → page-project-0
navigateTo('project', 1)     // → page-project-1
// etc.
```

### What navigateTo does
1. Triggers dark overlay animation (enter)
2. After 520ms: swaps `.active` class on pages, scrolls to top, updates nav
3. Triggers overlay exit animation
4. Calls `initReveal()` to set up scroll observers on new page

### Nav state
- On home: shows links + status dot, hides back button
- On project: hides links + status dot, shows "← all projects" back button

---

## Scroll reveal system

`initReveal()` runs after every page navigation:
1. Disconnects previous IntersectionObserver
2. Removes `.visible` from all `.reveal` elements on new page
3. Creates new observer (threshold: 0.08)
4. After 50ms delay: observes all `.reveal` elements

When element intersects → adds `.visible` → triggers CSS transition (opacity + translateY)

Stagger classes: `.rd1`, `.rd2`, `.rd3`, `.rd4` add transition-delay 0.1s–0.4s.

---

## Project preview (home page hover)

When hovering a `.project-row`:
- `#project-preview` div becomes visible
- The correct `.img-slot` gets `.active` class (cross-fade)
- Preview follows cursor with a lag: `pX += (tX - pX) * 0.1` per frame
- Pop sound plays on slot change (Web Audio API synthesized tone)
- Preview hides 80ms after last row mouseleave (delay allows moving between rows)

---

## Adding a new page / project

1. Add row to home projects list:
```html
<div class="project-row reveal" data-project="5">
  <span class="project-year">2024</span>
  <span class="project-cat">Category</span>
  <span class="project-name">Project Name</span>
  <span class="project-arrow">↗</span>
</div>
```

2. Add preview slot color to `#project-preview`:
```html
<div class="img-slot" id="slot-5" style="background:linear-gradient(...)"></div>
```

3. Add label to `projectMeta` array in JS:
```js
const meta=[..., {label:'category · type'}];
```

4. Add the full page:
```html
<div class="page" id="page-project-5">
  ...
</div>
```

5. Update "next project" link on project 4 to point to 5.
