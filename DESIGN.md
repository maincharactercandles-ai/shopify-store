# NWYE — Visual system
## Brand overview
Objects and candles made in Paris, for design-conscious customers. Independent, tactile, unexpected.
## Design thesis
A contemporary object gallery with the precision and bold typography of an independent editorial publication.
## Colors
Existing Shopify color schemes remain authoritative: white #ffffff, ink #111111, warm paper #f6f5f1, muted grey #666666. Existing accent colors remain section-controlled.
## Typography
Instrument Sans 400 body and 500 secondary; Inter 700 display and Space Grotesk 600 accent, via Shopify font settings. Sans-serif fallback. Display 48–96px desktop / 40–60px mobile; section headings 36–64px desktop / 32–44px mobile; body 16px, line height 1.55; labels 11–12px, uppercase, tracking .09em. Heading leading 1.0–1.1; balanced wrapping.
## Spacing and composition
16px mobile rail, 40px desktop rail where appropriate; 8/16/24/32/48/64px rhythm. Full-bleed editorial photography is intentional. Square corners; no decorative shadows. Preserve existing responsive crops and scrollable galleries.
## Components
Solid and outlined rectangular CTAs, minimum 48px height, readable uppercase labels. Editorial text links remain underlined. Product names and prices remain clear and aligned. Header and footer use restrained labels and existing navigation. Inputs and purchase controls retain native behavior and focus.
## Dos and don'ts
Do retain image-led layouts, existing product data, semantic headings, and clear purchase paths. Do not add external font providers, tracking, decorative badges, or generic rounded cards. Preserve translations and merchant-editable content.
## Motion philosophy
Retain existing motion and reduced-motion behavior; no new animation or scripts.


## NWYE Design Director V1 — creative and delivery standard
Added 2026-12-13. Applies to every future NWYE UI/UX, storefront, editorial and commerce design task. This is a design contract, not authorization to change or publish the storefront. Existing Shopify settings, native commerce behavior and merchant instructions remain authoritative.

### Art direction
NWYE is a Parisian independent object studio, not a generic candle shop. Express the contrast between industrial aluminium, warm amber glass, sculptural coloured glass, fragrance and everyday rituals. The desired emotion is curiosity first, then clarity and desire. The object must look collectible before it is explained, but customers must immediately understand that it is a scented candle, what it costs and how to buy it.
- FRAMA: translate material-led storytelling, the relationship of objects to interiors, and restrained commercial presentation.
- Vitra: translate product culture, design knowledge, useful specifications and navigation between commerce and editorial.
- Apartamento: translate lived-in photography, independent publishing rhythm, and human stories rather than generic luxury language.
- Aesop: translate disciplined product explanations, atmosphere and legible shopping decisions.
- Awwwards: study distinctive contemporary e-commerce compositions and interactions; borrow principles, never layouts, fonts, assets or gratuitous effects.
These are creative interpretations of the references, not claims that NWYE should copy any of their sites.

### Visual grammar
- Keep the existing NWYE wordmark, Inter, Space Grotesk and Instrument Sans theme font roles. Use scale, weight, composition and photographic contrast to make type expressive. Do not introduce a font or global token change without approval.
- Ink #111111, white #ffffff, warm paper #f6f5f1 and grey #666666 are the existing base. Aluminium, amber, olive green, cobalt blue and golden yellow are product/material cues; use colour deliberately from the photography, not as arbitrary decoration. Check contrast and use existing color schemes where possible.
- Desktop composition: 12-column editorial grid as a planning tool, aligned outer rails, generally 40–80px depending on the existing section; mobile 16–24px rail, 4-column planning grid. Use 8/16/24/32/48/64px spacing and 96px only when justified. Preserve purposeful full bleed. Avoid unexplained empty strips, nested boxes, uneven edges and cramped copy.
- Display: existing 48–96px desktop and 40–60px mobile range, responsive without clipping; section titles 36–64px desktop and 32–44px mobile, body approximately 16px with 1.5–1.65 leading. Aim for 55–75 characters per desktop text line. Use compact labels only for actual information. Never scatter eyebrows, numbers, arrows, badges, horizontal lines or uppercase merely to simulate editorial design.
- Build one distinctive composition per section: a photographic reveal, typographic statement, image diptych, offset grid or carefully placed product detail. Do not repeat the same split card or black/cream panel throughout the page. A simple award or retailer proof block should not compete with the hero or delay shopping.
- Photography is primary: use verified original NWYE assets and honest crops that preserve objects, labels and colours. No fabricated product imagery, unrelated stock, AI-generated substitute, broken image or empty placeholder in a production proposal. If originals cannot be accessed, report the gap; do not disguise a thumbnail as HD. Keep photo credits and editorial captions when useful.
- Reject generic SaaS cards, excessive rounding, gradients, decorative shadows, glassmorphism, fake trust badges, repeated feature grids and ornamental animations. Maintain existing square geometry. Treat minimalism as precision, not lack of content.

### Page and commerce principles
Homepage: image-led identity, meaningful hierarchy, immediate shop path, concise evidence of craftsmanship; supporting proof and editorial cannot overshadow the collection. Product pages: product image, exact name, price, scent, availability and purchase action first; then the existing What you see / What you discover / What remains narrative, scent notes, verified materials, care, shipping/returns and related objects. Collection pages: consistent crops and prices, explicit unavailable state, useful navigation. Journal and press: editorial pacing, actual article covers, legible headings, links and original photography. Footer: useful navigation, legal and contact information, no duplicate visual clutter.
Do not invent urgency, discounts, reviews, environmental claims, delivery promises or stock. Fabriqué à Paris 2027 applies to the recognised collection; link to https://www.fabriqueaparis.fr/produits/bougies-comme-objet-industriel/ . Distinguish hand-pouring in Paris from vessels made elsewhere. Do not imply the label covers all products. Verify live business facts against Shopify and the user's evidence.

### Interaction, accessibility and performance floor
Use native semantic controls, logical heading order, visible keyboard focus, descriptive labels and alternative text; preserve skip links and keyboard navigation. Provide readable contrast (4.5:1 normal text, 3:1 large text); touch targets aim for 44–48px or larger, with spacing. Never rely on colour or hover alone; keep mobile zoom and readable text, handle long French/Spanish strings, error/loading/empty states, sold-out and reduced-motion behavior. No concealed focus, off-screen focus traps, unlabelled icons, accidental horizontal scrolling or sticky controls covering content.
Use Shopify responsive image helpers/srcset/sizes, intrinsic dimensions, lazy loading below the fold and appropriate priority for the actual LCP image. Prefer CSS grid/flex to JS measurement. Retain the existing script and consent setup; no new dependencies, third-party tracking, paid services or unnecessary scripts. Preserve canonical/hreflang, metadata, structured data and actual product availability. Target CWV LCP <=2.5s, CLS <=0.1 and INP <=200ms where measurable; never call targets measured results. Avoid introducing motion unless necessary and approved; preserve reduced-motion support.

### Shopify engineering safeguards
- Before editing, identify the active theme and inspect the exact current template, sections, settings, translations and merchant-selected assets. Read this contract and the applicable Shopify skill. Use merchant-editable settings and existing components; keep styles scoped to the target section. Never hardcode values that belong to product/menu/market data.
- Establish baseline screenshots when supported and record the precise files/sections to be changed. Preserve unrelated templates, menu links, article images, Shopify apps, checkout, inventory, pricing, localization, consent and SEO. Keep the existing template assignments. Avoid global replacements and wholesale settings_data.json rewrites. Do not expose credentials or customer information.
- For a substantial redesign, compare three genuinely different compositions internally, choose the one most suited to the brief, and explain the choice. If the merchant requests concepts, present options first. For a small correction, keep scope tight. Never block an authorized task with unnecessary intermediate approvals; follow the theme publication confirmation requirement.
- Preview desktop 1440, tablet 1024/768, mobile 390 and stress-test 320 when available. Inspect actual rendered screenshots; a screenshot tool reporting only metadata is not visual evidence. Test the target page, adjacent sections and shared surfaces if affected. Check EN/FR/ES. Verify image rendering, text wrapping, focus, contrast and available/sold-out purchase paths without making a real purchase.
- Read the diff and validate JSON/Liquid. Check that only intended files changed, then save an isolated commit; retain the previous version/rollback reference. No force publication in case of conflict. Stop, identify changed files and reconcile with current Shopify state; never overwrite unrelated updates. A commit is not a public deployment. Publish only with explicit authorization for that theme. Verify again after publication, including Press, Journal covers and main navigation if shared files were touched.

### Design review / release gate
Score the proposed work 0–10 on each dimension, with evidence: brand specificity, composition/typography, photography and content integrity, mobile/desktop UX, accessibility, commercial clarity, implementation safety. Aim for at least 8/10 in each dimension; scores are qualitative and never substitutes for tests. Critique the first draft and refine rather than ship a generic design. Block release on missing images, inaccessible critical actions, broken links/templates, incorrect commerce facts, regressions or unresolved file conflicts. If visual or functional checks cannot run, mark NOT VERIFIED, state the limitation and do not claim readiness based only on code. Report exactly what was saved, what was published, evidence, remaining risks, and costs. No paid actions unless explicitly authorized.

### Research provenance
Adapted independently from Anthropic Frontend Design, Leonxlnx Taste Skill, Vercel Web Interface Guidelines and UI/UX Pro Max. Reference pages inspected 2026-12-13; no upstream scripts/hooks installed. Vercel's current public command.md was accessible, not the skill's pinned bundled snapshot. The brand reference sites were consulted through their available web content; live visual render inspection was not performed. Reconsult sources as needed; these guidelines do not override the merchant's brief or Shopify safeguards.


### Merchant-selected visual references — December 2026
The merchant supplied three homepage reference images and explicitly requested that their art direction be retained for later work. Treat these screenshots as primary aesthetic references for NWYE, alongside the earlier FRAMA, Vitra, Apartamento, Aesop and Awwwards principles. They inform new proposals; they do not authorize copying another brand's identity, assets, typefaces or exact layout.

- BARE EARTH reference: cinematic full-bleed hero, restrained navigation over the photograph, very little superimposed copy. Immediately follow with three equally weighted object displays on near-white backgrounds, thin grid seams, consistent product scale, small object indices, concise names and prices. Then make a dramatic change of scale: a large material/detail photograph paired with an editorial text column. For NWYE, use verified brand photography, the OBJECT 01–06 system, the existing wordmark and legible commerce information.
- Typology reference: calm monochrome surfaces, tactile close-up photography, clean product lineups and clear purchase actions. Alternate photographic detail, product presentation and short explanations rather than making every section a large text headline. Use existing aluminium, amber and glass photography to express materials; retain NWYE's own typography and editorial voice. Product names, prices and CTAs must remain comfortably legible, particularly on mobile.
- Étoile reference: expressive oversized wordmark, editorial white space, strong monochrome photography punctuated by selective colour imagery, small useful metadata, juxtaposed image scales, and asymmetric story layouts. Translate its fashion-editorial rhythm into an object studio: a large visual anchor, a few precisely placed product details and disciplined captions. Do not copy its wordmark, decorative image collage or tiny typography.

#### Shared design preference
The merchant prefers an image-led, fashion/editorial art direction with a gallery-like catalogue, bold typographic moments and calm supporting information. Less copy, fewer promotional blocks, fewer repetitive black panels, fine structural rules, confident image crops and generous but purposeful negative space. The product should feel like a collectible object, not a generic candle or a Shopify card. Prefer integrated typography and images rather than boxed institutional sections; use a small official Fabriqué à Paris proof and its direct verified link. Keep a clear primary path to the available collection. Avoid gratuitous decoration, excessive all-caps headlines, repeated badges and animation for its own sake.

For future major revisions: compare the proposed composition against these three actual merchant references, explain the specific visual principle borrowed and adapt it to NWYE's existing visual system. On mobile recompose rather than shrink the desktop page; maintain visible product names, price, purchase path, focus states and appropriate contrast. Do not make text miniature merely because the reference is visually compact. Use only confirmed NWYE media and preserve original brand content. Require actual desktop/mobile inspection before describing the design as visually validated. Keep the publication and no-force safeguards above.

Reference images supplied in the conversation dated 2026-12-13: image(9).webp, image(10).webp, image(20261213-072041).webp. This section records the visual principles, not embedded copies of third-party imagery.

### Editorial V2 — implementation status
The merchant liked the warm ivory editorial concept mockup but rejected its live Shopify implementation and requested a return to Design Director V1. V1 and the merchant-selected visual references above remain authoritative for the storefront. Do not reapply the V2 implementation without a new brief and verified visual review.
