# Claude Code Guide
### How to continue building this portfolio in Claude Code

---

## Setup (one time)

```bash
# 1. Install Node.js from nodejs.org if you don't have it

# 2. Install Claude Code
npm install -g @anthropic-ai/claude-code

# 3. Navigate to this folder
cd path/to/itamar-portfolio

# 4. Start Claude Code
claude

# 5. Start a local server (separate terminal) so Vimeo embeds work
npx serve .
# → open http://localhost:3000 in browser
```

---

## How to start each session

Paste this at the very beginning of every Claude Code session:

```
I'm continuing to build my personal portfolio. 
Read docs/DESIGN_SYSTEM.md and docs/PROJECTS_STATUS.md before touching anything.
The main file is index.html. All images live in assets/.
Today I want to: [describe what you want to do]
```

---

## Common tasks

### Add a real image (replace a placeholder)

Tell Claude Code:
> "Replace the hero image placeholder in project 2 with `assets/my-screenshot.png`"

It will find the `.img-ph` div and replace it with:
```html
<img src="assets/my-screenshot.png" alt="description"
  style="width:100%;height:100%;object-fit:cover;display:block">
```

### Add a Vimeo video

Tell Claude Code:
> "Add Vimeo video 123456789 to the Film 01 placeholder in project 1"

It will replace the placeholder div with:
```html
<iframe src="https://player.vimeo.com/video/123456789?color=c9f240&title=0&byline=0&portrait=0"
  style="width:100%;aspect-ratio:16/9;border:none;border-radius:12px;display:block"
  allowfullscreen>
</iframe>
```

### Add your photo to the intro

Drop `photo-itamar.jpg` in `assets/`, then tell Claude Code:
> "Replace the photo placeholder in Scene 2 of the intro with assets/photo-itamar.jpg"

### Add a new project

Tell Claude Code:
> "Add a new project called [name]. Year: [year]. Category: [category].
> Here's the brief: [paste content in Hebrew or English]"

Claude Code will:
1. Add the project row to the home page
2. Update the preview slot
3. Build the full project page following the existing pattern
4. Link it from the previous project's "next project" footer

### Update copy / text

Tell Claude Code exactly what to change:
> "In project 2, change the pull quote to: [new text]"
> "In the about section on the home page, change the tagline to: [new text]"

### Change a color or style

> "Make the insight card hover border slightly more visible — increase opacity from .25 to .4"

---

## What Claude Code can see

When you run `claude` in this folder, it can:
- Read and edit `index.html` directly
- See all files in `assets/`
- Read all docs in `docs/`

Drop images into `assets/` before asking Claude Code to use them.

---

## Things to never ask Claude Code to do

- ❌ "Rewrite the whole file" — always ask for targeted changes
- ❌ "Change the font" — DM Serif + DM Sans is the system, don't break it
- ❌ "Make it lighter / white background" — dark is intentional
- ❌ "Add a new framework or library" — keep it vanilla HTML/CSS/JS
- ❌ "Change the accent color" — #c9f240 is the brand

---

## Useful reference

| I want to... | Say to Claude Code... |
|---|---|
| See what's still missing | "Check docs/PROJECTS_STATUS.md and tell me what's missing" |
| Add a video | "Add Vimeo [ID] to [project] [film number]" |
| Add an image | "Replace [placeholder name] in [project] with assets/[filename]" |
| Add a project | "Add project [name] based on this brief: [text]" |
| Fix a layout bug | "The hero in project 2 looks broken — the title is in the wrong position. Read docs/DESIGN_SYSTEM.md first, then fix it to match project 0" |
| Update the contact | "Add my email [address] to the contact section" |
| Deploy | "Rename index.html stays as is, everything's in the folder, I'll drag to netlify.com/drop" |
