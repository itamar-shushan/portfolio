# Adding Content
### Copy-paste recipes for common tasks

---

## Adding an image

### Step 1 — drop the file
Put your image in `assets/`. Name it clearly:
```
assets/p0-before-nav.png          ← project 0, before/after nav
assets/p0-zoom-session.jpg        ← project 0, research session
assets/p2-template-center.png     ← project 2, hero
assets/p2-chat-entry.png          ← project 2, chat surface
assets/photo-itamar.jpg           ← your portrait for the intro
```

### Step 2 — replace the placeholder
Find the `.img-ph` div and replace the whole thing:

**Before (placeholder):**
```html
<div class="img-full reveal">
  <div class="img-ph">
    <div class="img-ph-inner" style="background:..."></div>
    <div class="img-cross">...</div>
    <div class="img-ph-label">label</div>
  </div>
</div>
```

**After (real image):**
```html
<div class="img-full reveal">
  <img src="assets/your-image.png" alt="description"
    style="width:100%;height:100%;object-fit:cover;display:block;border-radius:4px">
</div>
```

---

## Adding a Vimeo video

Get the video ID from the URL: `vimeo.com/123456789` → ID is `123456789`

```html
<iframe
  src="https://player.vimeo.com/video/123456789?color=c9f240&title=0&byline=0&portrait=0"
  style="width:100%;aspect-ratio:16/9;border:none;border-radius:12px;display:block"
  allowfullscreen>
</iframe>
```

`color=c9f240` → progress bar matches the portfolio accent color
`title=0&byline=0&portrait=0` → clean player, no Vimeo branding

---

## Adding a local video

If you have an `.mp4` file:
```html
<video
  style="width:100%;aspect-ratio:16/9;border-radius:12px;display:block;background:#000"
  controls
  preload="metadata">
  <source src="assets/your-video.mp4" type="video/mp4">
</video>
```

⚠️ Keep videos under 50MB for reasonable page load. Use Vimeo for anything bigger.

---

## Adding a new project — full template

Replace `N` with the project index (5, 6, etc.)

### 1. Home page row
```html
<div class="project-row reveal" data-project="N">
  <span class="project-year">2024</span>
  <span class="project-cat">Category · Subcategory</span>
  <span class="project-name">Project Name</span>
  <span class="project-arrow">↗</span>
</div>
```

### 2. Preview slot (inside #project-preview div)
```html
<div class="img-slot" id="slot-N" style="background:linear-gradient(135deg,#COLOR1,#COLOR2)"></div>
```

### 3. Preview meta label (in JS projectMeta array)
```js
{label:'category · subcategory'}
```

### 4. Full project page
```html
<div class="page" id="page-project-N">

  <section class="proj-hero">
    <div class="proj-hero-bg">
      <div style="position:absolute;inset:0;background:linear-gradient(135deg,#DARK,#LESS_DARK)"></div>
      <div class="proj-hero-gradient"></div>
    </div>
    <div class="proj-scroll-cue"><div class="proj-scroll-line"></div><span>scroll</span></div>
    <div class="proj-hero-meta">
      <div>
        <div class="proj-hero-tag">Category · Company · Year</div>
        <h1 class="proj-hero-title">Project<br><em>Name</em></h1>
      </div>
      <div class="proj-hero-right">
        <div class="proj-stat"><strong>Company</strong>Company</div>
        <div class="proj-stat"><strong>Duration</strong>Timeline</div>
        <div class="proj-stat"><strong>My Role</strong>Role</div>
      </div>
    </div>
  </section>

  <div class="overview-strip reveal">
    <div class="ov-item"><div class="ov-label">The problem</div><div class="ov-value">One sentence</div></div>
    <div class="ov-item"><div class="ov-label">Approach</div><div class="ov-value">One sentence</div></div>
    <div class="ov-item"><div class="ov-label">My role</div><div class="ov-value">One sentence</div></div>
    <div class="ov-item"><div class="ov-label">Outcome</div><div class="ov-value">One sentence</div></div>
  </div>

  <div class="proj-content">

    <div class="proj-section">
      <div class="s-label reveal"><strong>.context</strong></div>
      <div class="intro-grid">
        <div class="intro-big reveal">The central <em>question or challenge</em> of the project.</div>
        <div class="intro-body reveal rd2">
          <p>Background paragraph one.</p>
          <p>Background paragraph two.</p>
        </div>
      </div>
    </div>

    <!-- add more sections as needed -->

  </div>

  <div class="next-proj" onclick="navigateTo('project', N+1)">
    <div><div class="next-proj-label">next project</div><div class="next-proj-title">Next Project Name</div></div>
    <div class="next-arrow">↗</div>
  </div>

</div>
```

---

## Replacing the intro photo

Drop `photo-itamar.jpg` in `assets/`. Then find Scene 2 (`#s2`) and replace the `.photo-ph` div:

**Before:**
```html
<div class="photo-ph">
  <svg ...></svg>
</div>
```

**After:**
```html
<img src="assets/photo-itamar.jpg" alt="Itamar Ben Shushan"
  style="width:100%;height:100%;object-fit:cover;object-position:top">
```

The `.photo-wrap` already has `border-radius:24px`, `transform:rotate(-4deg)`, and the float animation — the photo inherits all of it automatically.

---

## Writing copy — tone guide

- **Headlines:** One strong idea. No fluff. Can be poetic but must be clear.
- **Body:** Short sentences. One idea per sentence. `color:var(--muted)` means it should earn its place.
- **Serif italic `<em>`:** Use for the emotional/poetic half of a headline contrast.
- **Numbers:** Always real. Never made up. If unknown, leave placeholder label.
- **Labels:** Always lowercase. Always with `.` prefix.
- **Pull quote:** One per project max. Should be the sharpest single insight of the whole case study.
