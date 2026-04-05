# Phase 8 — QA

Final gate. Nothing ships until this passes.

## Step 1 — Design Review

Invoke `design-critique`.

Review every page against the Creative Concept sentence.
For each page ask:
- Does this page feel like [the Creative Concept]?
- Is there anything that drifts from the established aesthetic?
- Does visual hierarchy draw the eye to the primary CTA?
- Is spacing consistent with DESIGN.md?
- Do animations enhance or distract?

Flag CRITICAL (must fix), HIGH (should fix), LOW (nice to fix).
Fix all CRITICAL and HIGH before proceeding.

## Step 2 — Accessibility

Invoke `wcag-accessibility-audit`.

Check against WCAG 2.1 AA:
- Colour contrast: text on background minimum 4.5:1, large text 3:1
- Focus states: visible on all interactive elements
- Alt text: present and descriptive on all images
- ARIA labels: on all icon-only buttons and interactive elements
- Keyboard navigation: tab order logical, no keyboard traps
- Skip links: "Skip to main content" present
- Form labels: every input has an associated label
- Heading hierarchy: H1 → H2 → H3, no skipped levels

Fix all CRITICAL (contrast failures, missing alt text, keyboard traps) before marking complete.

## Step 3 — Final Checklist

- [ ] Creative concept sentence: every page answers it
- [ ] Primary CTA: visible without scrolling on desktop and mobile
- [ ] Mobile: all pages tested at 375px, 768px, 1280px
- [ ] All links work — no 404s
- [ ] All images load — no broken src paths
- [ ] Meta titles and descriptions present on every page
- [ ] Schema markup valid (test at schema.org/validator)
- [ ] sitemap.xml accessible at /sitemap.xml
- [ ] robots.txt accessible at /robots.txt
- [ ] No console errors

## Output

Append to `.studio/phase-log.md`:
```
Phase 8 — COMPLETE
Design issues fixed: [count]
Accessibility issues fixed: [count]
QA checklist: all passed
```

Print final summary to user:
```
## Website Studio — Build Complete

**Project:** [name]
**Creative concept:** [concept]
**Pages built:** [list]
**Skills invoked:** [count]

**Next steps:**
1. Deploy to Vercel/Netlify — `vercel --prod` or `netlify deploy --prod`
2. Connect your domain in the hosting dashboard
3. Submit sitemap to Google Search Console: [sitemap URL]
4. Set up uptime monitoring (Better Uptime, UptimeRobot)
5. Return here and run `/website-studio` on any new page additions
```
