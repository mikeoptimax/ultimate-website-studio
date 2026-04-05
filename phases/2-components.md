# Phase 2 — Component Library Setup

Set up the component foundation. No pages built yet — this is scaffolding only.

## Step 1 — Base Layer (always)

Invoke `shadcn/ui`.
Install shadcn. Configure with DESIGN.md tokens:
- Map --color-* variables to shadcn's CSS variable names
- Set border-radius from --radius-md
- Configure dark mode if the palette calls for it

## Step 2 — Animated Layer (conditional)

Read `decisions/components.md`. Based on the Creative Concept, pick:

**magic-ui** → SaaS, product, startup, modern B2B
**animated-component-libraries** → agency, portfolio, editorial, luxury
**both** → if the site has both marketing and product demo sections

Invoke the chosen skill. Configure component tokens from DESIGN.md.

## Step 3 — Font Setup

Create `src/lib/fonts.ts` with next/font or direct @font-face imports from DESIGN.md.
Wire fonts into `src/styles/globals.css` as CSS variables.

## Step 4 — Stitch + shadcn bridge

Invoke `stitch-skills@shadcn-ui`.
This ensures Stitch-generated HTML in Phase 4 maps correctly to shadcn components.

## Output

Record in `.studio/decisions.md`:
```
Component stack: shadcn + [animated layer chosen]
Reason: [one line from decisions/components.md]
```

Append to `.studio/phase-log.md`:
```
Phase 2 — COMPLETE
Components: [stack]
```
