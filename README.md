# Itamar Ben Shushan — Portfolio
### Built in Claude · Continued in Claude Code

---

## Quick start

```bash
# Just open in browser — no build tools needed
open index.html

# Or serve locally for Vimeo embeds to work:
npx serve .
# → http://localhost:3000
```

> **Note:** Vimeo iframes require a server (not file://) to load. Use `npx serve .` or VS Code Live Server.

---

## Folder structure

```
itamar-portfolio/
├── index.html          ← entire site, one file
├── assets/             ← all images go here
│   ├── img-nav-behavior.png       (Project 0 hero)
│   ├── img-release-status.png     (Project 0 data)
│   ├── img-ai-usage.png           (Project 0 data)
│   ├── img-agents-funnel.png      (Project 0 wide)
│   ├── img-kickoff.jpg            (Project 1 hero)
│   └── placeholders/              ← drop future images here first
├── docs/
│   ├── DESIGN_SYSTEM.md           ← colors, fonts, spacing, rules
│   ├── ARCHITECTURE.md            ← how the SPA works
│   ├── PROJECTS_STATUS.md         ← what's done, what's missing
│   ├── CLAUDE_CODE_GUIDE.md       ← how to work with Claude Code
│   └── ADDING_CONTENT.md         ← recipes for images, videos, new projects
└── README.md                      ← this file
```

---

## Deploy in 30 seconds

1. Go to **netlify.com/drop**
2. Drag the entire `itamar-portfolio/` folder
3. Done — you get a live URL instantly

For a custom domain: buy on Namecheap → point DNS to Netlify (takes ~10 min).

---

## Current project status

| # | Project | Status |
|---|---------|--------|
| 0 | monday.com — The AI Platform | ✅ Full content + 4 real images |
| 1 | Jazz UI — Three Principles | ✅ Full content + 2 videos + 1 image · needs video 01 |
| 2 | Beyond Templates | ✅ Full content · needs all images + videos |
| 3 | — | 🔲 Shell, ready to fill |
| 4 | — | 🔲 Shell, ready to fill |
