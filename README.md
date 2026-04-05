# ultimate-website-studio

A single Claude Code skill that takes any website brief and produces a complete, deployed-ready site — design system, React components, AI imagery, copy, SEO, and QA — across 9 structured phases. No jumping between tools or losing context between steps. One `/website-studio` invocation drives the entire build.

## Install

```bash
npx skills add mikeoptimax/ultimate-website-studio@website-studio -g
```

## Prerequisites

All 28 dependent skills must be installed before running. Install by category:

### Design System
```bash
npx skills add mikeoptimax/frontend-design -g
npx skills add mikeoptimax/gsap-react -g
npx skills add mikeoptimax/scroll-experience -g
```

### Components
```bash
npx skills add mikeoptimax/shadcn-builder -g
npx skills add mikeoptimax/stitch-components -g
npx skills add mikeoptimax/frontend-patterns -g
npx skills add mikeoptimax/frontend-slides -g
```

### Animation
```bash
npx skills add mikeoptimax/gsap-react -g
npx skills add mikeoptimax/scroll-experience -g
npx skills add mikeoptimax/framer-motion-patterns -g
```

### AI Media
```bash
npx skills add mikeoptimax/banana -g
npx skills add mikeoptimax/nano-banana-pro-prompts-recommend-skill -g
npx skills add mikeoptimax/short-form-video -g
npx skills add mikeoptimax/viral-reels -g
```

### Copy
```bash
npx skills add mikeoptimax/copywriting -g
npx skills add mikeoptimax/landing-page-copywriter -g
npx skills add mikeoptimax/stop-slop -g
npx skills add mikeoptimax/copy-editing -g
npx skills add mikeoptimax/product-marketing-context -g
npx skills add mikeoptimax/hundred-million-offers -g
npx skills add mikeoptimax/value-proposition-canvas -g
```

### SEO
```bash
npx skills add mikeoptimax/ai-seo -g
npx skills add mikeoptimax/seo-audit -g
npx skills add mikeoptimax/schema-markup -g
npx skills add mikeoptimax/site-architecture -g
npx skills add mikeoptimax/programmatic-seo -g
```

### QA
```bash
npx skills add mikeoptimax/qa -g
npx skills add mikeoptimax/web-performance-optimization -g
npx skills add mikeoptimax/e2e-testing -g
```

## Usage

```
/website-studio
```

Claude Code will prompt for your brief (one sentence to several paragraphs), then run all 9 phases end to end. You can also resume a paused build — it reads `.studio/phase-log.md` to pick up where it left off.

## What It Creates

```
[project-name]/
├── PROJECT.md                    # Brief, concept, decisions log
├── SITE.md                       # Page map and routing
├── DESIGN.md                     # Full design system
├── IMAGES.md                     # AI media prompts and asset index
├── src/
│   ├── components/ui/            # Primitive components (shadcn/stitch)
│   ├── components/sections/      # Page sections
│   ├── components/layout/        # Nav, footer, wrappers
│   ├── pages/                    # Route pages
│   ├── styles/globals.css        # CSS custom properties
│   └── lib/fonts.ts              # Font configuration
├── public/images/                # Generated AI images
├── public/video/                 # Generated video assets
└── .studio/
    ├── phase-log.md              # Phase completion tracker
    ├── skills-invoked.md         # Audit trail of skills used
    ├── decisions.md              # Key architectural decisions
    └── next-prompt.md            # Handoff prompt for next session
```

## Phase Overview

| # | Phase | What happens |
|---|-------|-------------|
| -1 | Prompt Enhancer | Expands a thin brief into a full creative direction |
| 0 | Brand Discovery | Feel words, anti-patterns, audience, CTA, site map |
| 1 | Design System | Typography, colour, spacing, tokens → DESIGN.md |
| 2 | Components | UI primitives, section components, layout shell |
| 3 | AI Media | Hero images, feature illustrations, optional video |
| 4 | Build | Assemble pages from components and assets |
| 5 | Copy | Headlines, body, microcopy — slop-free |
| 6 | SEO | Meta, schema, OG, sitemap, robots, internal links |
| 7 | Performance | Core Web Vitals, image optimisation, bundle size |
| 8 | QA | Cross-browser, responsive, accessibility, E2E smoke |

## GitHub

https://github.com/mikeoptimax/ultimate-website-studio
