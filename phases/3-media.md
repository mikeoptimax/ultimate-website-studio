# Phase 3 — AI Media Generation

Generate all visual assets before the build starts so Phase 4 has everything it needs.

## Step 1 — Logo (conditional)

Ask: "Do you have an existing logo?" 
If no: invoke `logo-design-guide`. Generate 3 SVG logo concepts matching the Creative Concept.
If yes: ask them to drop the file into `public/images/logo.svg`. Skip logo generation.

## Step 2 — Image Prompts

For each section in SITE.md that needs imagery, write a prompt to IMAGES.md first.

Prompt formula:
"[Subject]. [Mood from Creative Concept]. [Colour palette reference]. [Lighting]. [Style]. No text. No UI. Photorealistic."

Sections to cover minimum: Hero, Features/Services, About, Testimonials/Social proof, CTA/Footer.

## Step 3 — Image Generation

Invoke `banana` for all prompts in IMAGES.md.
Save outputs to `public/images/[section-name].jpg`.
Update IMAGES.md with the actual asset path and mark Status: generated.

If a specific model is needed (user requested Flux, SDXL, etc.):
Invoke `inference-sh/ai-image-generation` instead for those specific shots.

## Step 4 — Video Hero (conditional)

Read `decisions/media.md`.
Generate video if: user confirmed video hero in Phase 0, OR Creative Concept is cinematic/editorial/immersive.
Skip if: primary CTA conversion site — video would distract.

If generating:
- Use the Hero image prompt from IMAGES.md as the video reference
- Invoke `inference-sh/ai-video-generation`
- Target: 6-10 seconds, seamlessly looping, no audio
- Save to `public/video/hero.mp4`
- Update IMAGES.md

## Output

All assets in `public/`. IMAGES.md fully updated with paths and status.

Append to `.studio/phase-log.md`:
```
Phase 3 — COMPLETE
Images: [count] generated
Video: [yes/no]
Logo: [generated/provided]
```
