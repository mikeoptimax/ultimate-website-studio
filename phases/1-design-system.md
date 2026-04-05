# Phase 1 — Design System

Build the full design system from the Creative Concept and confirmed palette + type choices.

## Step 1 — Type System

Invoke `brand-typography-systems`.
Generate the full type scale: display, h1-h4, body-lg, body, body-sm, caption, label.
For each: font-family, size (rem), line-height, font-weight, letter-spacing.

Invoke `typography-expert`.
Validate the pairing against the Creative Concept. Flag any conflicts. Confirm optical sizing works across mobile and desktop.

## Step 2 — Visual Principles

Invoke `impact-designer`.
Define visual weight hierarchy: what draws the eye first, second, third on a page.
Set contrast ratios, dominant element rules, negative space approach.

Invoke `visual-designer`.
Define composition rules: grid columns (desktop/tablet/mobile), spacing scale, asymmetry rules, section rhythm.

## Step 3 — UX Architecture

Invoke `ui-ux-pro-max`.
Validate information architecture against the sitemap. Check: does the page order match the user journey? Is the primary CTA reachable within 2 clicks from any page? Flag any friction points.

## Step 4 — Stitch Home Screen

Invoke `stitch-design`.
Prompt: "Generate a home screen for [business name]. Creative concept: [concept]. Palette: [colours]. Type: [fonts]. Feel: [3 words]. Primary CTA: [CTA]."

Run `design-md` on the output to capture everything into DESIGN.md.
Generate SITE.md from the Enhanced Brief using `templates/SITE.md.template`.

## Output

Completed DESIGN.md and SITE.md written to project root.

Append to `.studio/phase-log.md`:
```
Phase 1 — COMPLETE
Design system: [summary]
Pages in SITE.md: [count]
```
