---
name: website-studio
description: Full-service website design and build studio. Takes any brief and produces a complete, deployed-ready website with design system, AI imagery, React components, copy, SEO, and QA. Invoke with /website-studio.
---

# website-studio

## What this skill does

This is an **orchestrator**. It never does design, copy, or build work directly — it reads the right phase file and invokes the right specialist skill at the right moment. Your role when running this skill is to drive the phase sequence, maintain state in `.studio/`, and hand off cleanly between phases.

One brief in. One complete site out.

---

## Required Skills

All of the following must be installed before running. If any are missing, stop and prompt the user to install them.

```bash
# Design System
npx skills add mikeoptimax/frontend-design -g
npx skills add mikeoptimax/gsap-react -g
npx skills add mikeoptimax/scroll-experience -g

# Components
npx skills add mikeoptimax/shadcn-builder -g
npx skills add mikeoptimax/stitch-components -g
npx skills add mikeoptimax/frontend-patterns -g
npx skills add mikeoptimax/frontend-slides -g

# Animation
npx skills add mikeoptimax/framer-motion-patterns -g

# AI Media
npx skills add mikeoptimax/banana -g
npx skills add mikeoptimax/nano-banana-pro-prompts-recommend-skill -g
npx skills add mikeoptimax/short-form-video -g
npx skills add mikeoptimax/viral-reels -g

# Copy
npx skills add mikeoptimax/copywriting -g
npx skills add mikeoptimax/landing-page-copywriter -g
npx skills add mikeoptimax/stop-slop -g
npx skills add mikeoptimax/copy-editing -g
npx skills add mikeoptimax/product-marketing-context -g
npx skills add mikeoptimax/hundred-million-offers -g
npx skills add mikeoptimax/value-proposition-canvas -g

# SEO
npx skills add mikeoptimax/ai-seo -g
npx skills add mikeoptimax/seo-audit -g
npx skills add mikeoptimax/schema-markup -g
npx skills add mikeoptimax/site-architecture -g
npx skills add mikeoptimax/programmatic-seo -g

# QA
npx skills add mikeoptimax/qa -g
npx skills add mikeoptimax/web-performance-optimization -g
npx skills add mikeoptimax/e2e-testing -g
```

---

## Phase Flow

Each phase reads its own instruction file. Execute them in order. Do not skip phases unless the user explicitly requests it. Log completion after each phase to `.studio/phase-log.md`.

| Phase | Name | Instruction File | Primary Skills Invoked |
|-------|------|-----------------|------------------------|
| -1 | Prompt Enhancer | `phases/-1-prompt-enhancer.md` | (internal — no external skill) |
| 0 | Brand Discovery | `phases/0-brand.md` | product-marketing-context, value-proposition-canvas |
| 1 | Design System | `phases/1-design-system.md` | frontend-design |
| 2 | Components | `phases/2-components.md` | shadcn-builder, stitch-components, frontend-patterns, gsap-react, scroll-experience, framer-motion-patterns |
| 3 | AI Media | `phases/3-media.md` | banana, nano-banana-pro-prompts-recommend-skill, short-form-video |
| 4 | Build | `phases/4-build.md` | frontend-patterns, frontend-slides |
| 5 | Copy | `phases/5-copy.md` | copywriting, landing-page-copywriter, hundred-million-offers, stop-slop, copy-editing |
| 6 | SEO | `phases/6-seo.md` | ai-seo, schema-markup, site-architecture, seo-audit |
| 7 | Performance | `phases/7-performance.md` | web-performance-optimization |
| 8 | QA | `phases/8-qa.md` | qa, e2e-testing |

---

## Project Scaffold

**Before Phase -1 begins**, check whether a project directory already exists (i.e. `.studio/phase-log.md` is present — see Phase Resumption below). If starting fresh, ask the user for the project slug (kebab-case directory name), then create the full scaffold:

```
[project-name]/
├── PROJECT.md                    ← copy from templates/PROJECT.md.template, fill placeholders
├── SITE.md                       ← copy from templates/SITE.md.template, fill placeholders
├── DESIGN.md                     ← copy from templates/DESIGN.md.template, fill placeholders
├── IMAGES.md                     ← copy from templates/IMAGES.md.template, fill placeholders
├── src/
│   ├── components/
│   │   ├── ui/                   ← primitive components (Button, Card, Input, Badge, etc.)
│   │   ├── sections/             ← page section components (Hero, Features, Pricing, etc.)
│   │   └── layout/               ← Nav, Footer, PageWrapper, AnnouncementBar
│   ├── pages/                    ← route pages (index.tsx, features.tsx, pricing.tsx, etc.)
│   ├── styles/
│   │   └── globals.css           ← CSS custom properties from DESIGN.md
│   └── lib/
│       └── fonts.ts              ← next/font or @fontsource configuration
├── public/
│   ├── images/                   ← AI-generated image assets (populated in Phase 3)
│   └── video/                    ← video assets (populated in Phase 3)
└── .studio/
    ├── phase-log.md              ← phase completion timestamps and status
    ├── skills-invoked.md         ← audit trail: which skill, which phase, what output
    ├── decisions.md              ← key architectural and creative decisions with rationale
    └── next-prompt.md            ← handoff prompt if the session ends mid-build
```

After creating the scaffold, populate `.studio/phase-log.md` with:

```markdown
# Phase Log — [project-name]
Created: [ISO timestamp]

| Phase | Name | Status | Completed At |
|-------|------|--------|--------------|
| -1 | Prompt Enhancer | PENDING | — |
| 0 | Brand Discovery | PENDING | — |
| 1 | Design System | PENDING | — |
| 2 | Components | PENDING | — |
| 3 | AI Media | PENDING | — |
| 4 | Build | PENDING | — |
| 5 | Copy | PENDING | — |
| 6 | SEO | PENDING | — |
| 7 | Performance | PENDING | — |
| 8 | QA | PENDING | — |
```

---

## Phase Resumption

If `.studio/phase-log.md` already exists in a project directory:

1. Read the file.
2. Find the first phase with status `PENDING` or `IN_PROGRESS`.
3. Inform the user: "Resuming [project-name] from Phase [N] — [Phase Name]."
4. Proceed from that phase. Do not re-run completed phases unless the user explicitly asks.

If the user provides a project directory path when invoking `/website-studio`, check that path first. Otherwise check the current working directory.

---

## Phase Execution Protocol

For each phase:

1. Read the phase instruction file (e.g. `phases/1-design-system.md`).
2. Mark the phase `IN_PROGRESS` in `.studio/phase-log.md`.
3. Invoke the required skills as instructed by the phase file.
4. Write all outputs to the appropriate project files.
5. Log any decisions to `.studio/decisions.md`.
6. Log skills used to `.studio/skills-invoked.md`.
7. Mark the phase `COMPLETE` with a timestamp in `.studio/phase-log.md`.
8. Confirm completion to the user before proceeding to the next phase.

If a phase produces output that affects a prior document (e.g. Phase 1 finalises fonts first referenced in Phase 0), update the earlier document.

---

## Completion Summary

After Phase 8 marks `COMPLETE`, print a structured summary:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  WEBSITE STUDIO — BUILD COMPLETE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Project:          [project-name]
  Creative concept: [one-sentence concept from PROJECT.md]
  Completed:        [ISO timestamp]

  Pages built:
  • [list each page from SITE.md with its route]

  Skills invoked:
  • [list every skill used, grouped by phase]

  Key decisions:
  • [list top 3–5 decisions from .studio/decisions.md]

  Next steps for deployment:
  1. Review all pages at localhost:[port] — run: npm run dev
  2. Check IMAGES.md — confirm all assets are APPROVED
  3. Set environment variables (see .env.example if present)
  4. Run: npm run build && npm run preview — verify no build errors
  5. Deploy: [deployment command based on framework and target]
  6. Submit sitemap to Google Search Console
  7. Set up uptime monitoring

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```
