# Phase 6 — SEO

Bake SEO into the structure, not as an afterthought. Every page gets a complete technical and content SEO pass.

## Step 1 — On-Page SEO

Invoke `ai-seo`.

For each page in SITE.md:
- **Title tag:** under 60 chars, primary keyword near the front, brand name at end
- **Meta description:** under 155 chars, includes primary keyword, ends with implicit or explicit CTA
- **H1:** one per page, matches search intent, includes primary keyword naturally
- **H2s:** target secondary keywords and questions
- **URL slug:** lowercase, hyphens, no stop words, descriptive
- **Image alt text:** descriptive, keyword-aware, not stuffed
- **Internal links:** every page links to at least 2 others with descriptive anchor text

Write all SEO metadata to a `src/lib/seo.ts` config file for easy management.

## Step 2 — Structured Data

Invoke `schema-markup`.

Apply per page type:
- All pages: `Organization`, `WebSite`, `BreadcrumbList`
- Home: `LocalBusiness` (if applicable) or `Organization` with full details
- Pricing: `Offer` or `PriceSpecification`
- About: `Person` or `Team`
- Contact: `ContactPage`, `PostalAddress`
- Blog (if present): `Article`, `BlogPosting`

Inject as `<script type="application/ld+json">` in each page's `<head>`.

## Step 3 — Technical SEO

Invoke `site-architecture`.

- Canonical URLs on every page (self-referencing)
- `robots.txt` — allow all, block `/api/` if present
- `sitemap.xml` — all pages, lastmod dates, priority weights
- Open Graph tags on every page (og:title, og:description, og:image, og:url)
- Twitter Card meta tags
- `hreflang` if the site will serve multiple languages
- No broken internal links

## Output

Append to `.studio/phase-log.md`:
```
Phase 6 — COMPLETE
Pages optimised: [list]
Schema types: [list]
Sitemap: generated
```
