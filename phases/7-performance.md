# Phase 7 — Performance

Hit Core Web Vitals targets before QA. A beautiful site that loads slowly is a failed site.

## Targets

| Metric | Target |
|--------|--------|
| LCP (Largest Contentful Paint) | < 2.5s |
| CLS (Cumulative Layout Shift) | < 0.1 |
| INP (Interaction to Next Paint) | < 200ms |
| Total page weight (home) | < 1MB |
| Time to Interactive | < 3.5s |

## Invoke web-performance-optimization

Work through each area:

**Images:**
- Convert all to WebP (or AVIF where supported)
- Set explicit width + height on every `<img>` to prevent CLS
- Lazy-load everything below the fold (`loading="lazy"`)
- Hero image: preload with `<link rel="preload">`
- Use `next/image` (Next.js) or equivalent for automatic optimisation

**Video:**
- Lazy-load video hero — show poster image until intersection observer fires
- Compress to H.264 + WebM fallback
- Never autoplay with audio

**Fonts:**
- Subset fonts — only load character sets actually used
- Use `font-display: swap`
- Preconnect to font CDN: `<link rel="preconnect" href="https://fonts.googleapis.com">`
- Self-host fonts if performance is critical

**CSS:**
- Remove unused Tailwind classes via PurgeCSS / Tailwind JIT
- Critical CSS inlined in `<head>`, rest deferred

**JavaScript:**
- Code-split by route
- Defer non-critical scripts
- Remove any unused dependencies

**Caching:**
- Set `Cache-Control: public, max-age=31536000, immutable` on static assets
- HTML: `Cache-Control: no-cache` (revalidate on each request)

## Final Aesthetic Check

Invoke `frontend-design`.
Confirm no visual quality was lost during optimisation. Check: do images still look sharp? Do animations still fire correctly? Does the hero still render as designed?

## Output

Append to `.studio/phase-log.md`:
```
Phase 7 — COMPLETE
Estimated LCP: [x]s
Estimated page weight: [x]KB
Issues fixed: [count]
```
