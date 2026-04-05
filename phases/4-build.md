# Phase 4 — Site Build

Build every page in SITE.md. Every decision has already been made — execute without deviation from DESIGN.md.

## Step 1 — Page Generation

Invoke `stitch-loop`.
For each page in SITE.md:
- Pass the page purpose, key sections, and primary CTA
- Reference DESIGN.md for all visual decisions
- Reference IMAGES.md for all imagery (use the asset paths, not AI generation)
- Wire navigation: every page links to all other pages correctly
- Save HTML to `src/pages/[route].html`
- Write next task to `.studio/next-prompt.md` (stitch-loop handles this automatically)

Do not move to Step 2 until all pages in SITE.md have status: built.

## Step 2 — shadcn Integration

Invoke `stitch-skills@shadcn-ui`.
Convert Stitch-generated components to shadcn equivalents.
Map: buttons → Button, forms → Input/Label/Form, cards → Card, dialogs → Dialog.

## Step 3 — Animation Library

Read `decisions/animation.md`. Pick GSAP or Framer. Record in `.studio/decisions.md`.

**If GSAP:**
Invoke `gsap-react`.
Apply to: hero entrance sequence, section scroll triggers, any text animations.
Keep non-hero animations subtle — GSAP is for the moments that matter.

**If Framer Motion:**
Invoke `framer-motion-animator`.
Apply to: page transitions, section reveals (fade+slide), interactive component states.

Always invoke `ui-animation` for micro-interaction patterns (hover states, button feedback, focus rings).

## Step 4 — React Conversion

Run `react-components` skill.
Convert every page from HTML to proper React components.
Structure:
- `src/components/ui/` — shadcn base + primitive components
- `src/components/sections/` — Hero, Features, Pricing, Testimonials, CTA, Footer, etc.
- `src/components/layout/` — Nav, Layout wrapper
- `src/pages/` — page files that compose sections

Apply DESIGN.md Tailwind tokens to `tailwind.config.js`.

## Output

Full React site built and structured.

Append to `.studio/phase-log.md`:
```
Phase 4 — COMPLETE
Pages built: [list]
Animation: [GSAP/Framer]
Components: [count]
```
