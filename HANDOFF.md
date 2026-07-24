# YSLK! — Handoff Brief (post-rebrand state)

This is the current, settled state of the Yislaaik!/YSLK! marketing site repo as of this handoff. Everything below reflects what's actually in the repo right now — treat it as ground truth for continuing the build, not as a plan still to be executed.

## What YSLK! is

South African SMB marketing agency. Automates the "grind" (sales, marketing, comms, website, SEO) so business owners can focus on operations instead.

- Name: Yislaaik! — logo shorthand YSLK!
- Payoff line: **Automate. Grow. Repeat.**
- Positioning: Yislaaik! is the marketing partner for South African SMBs who are gatvol of the grind — automating the chaos so they can stop stressing and start saying "Izzit?"
- Voice: genuine, fun, solution-oriented, cheeky — a capable friend and a tech fundi, not a corporate agency. Recurring tone words used throughout the copy: lekker, sharp-sharp, fundi, izzit, ag shame, domkop, larny, bakkie, braai, voetsek, dinges.
- Product ladder: **Audit** (entry point, everyone starts here) → **Website / Meta / Google** (independent modules, pick any combination, each in three tiers: Essentials, Pro, Full) → **SEO & Visibility** (add-on) → **Growth Retainer** (ongoing). Audit and Growth Retainer are single-offer products, not tiered.

## Delivery model — this is a WordPress site, not a framework app

Every page ships as **two plain HTML files**, no build step, no framework:

1. A **standalone `.html`** file — a complete document, real relative hrefs (`index.html`, `book-audit.html`, `product-meta.html`, etc.), used for local preview/dev and as the working source of truth for content.
2. A **`*-wordpress-embed.html`** fragment — the same page's content and styles scoped inside a single `<div class="yslk-site">` wrapper, meant to be pasted whole into one WordPress Custom HTML block (or an Elementor/Divi HTML widget) per page. All CSS selectors are scoped under `.yslk-site` so the fragment's styles can't leak into the surrounding WP theme, and the theme's styles can't leak in either. Internal links in the embed files use root-relative WordPress-style paths (`/`, `/book-audit/`, `/the-system/`, `/services/meta/`) as placeholders — **these need to be swapped for the real WordPress page slugs before publishing** (search for the `TODO` comments at the top of each embed file).

There is no Next.js, no npm, no package.json in this repo. Do not introduce a framework unless the user explicitly asks for a different delivery model again — WordPress-paste-ability has been reconfirmed twice as a hard requirement.

## Brand system (current, live in code)

- **Deep Navy `#001F3F`** — anchor, dominant: backgrounds (nav badge, dark bands), body text ink, logo badge fill
- **White `#FFFFFF`** — base, dominant
- **Turquoise `#00B8D4`** — secondary: icons, links, dashed image-placeholder borders, logo wordmark colour, secondary status tags
- **Sunshine Yellow `#FFD600`** — the "pop" colour actually in use across every page right now (CTA buttons, hero word accent's counterpart, cta-bands)
- **Vibrant Coral `#FF6B6B`** — defined as a CSS token (`--coral`) on every page but **not yet used anywhere** — reserved as an alternate pop for future pages; brand rule is never mix yellow and coral as pop colours on the same page

Type: `Orbitron` for the logo badge, the giant hero wordmark, and page H1/H2s (used sparingly); `Montserrat` for all body copy; `JetBrains Mono` for eyebrow labels, status tags, and mono-style small text.

Logo: a badge lockup, not an image asset. Implemented purely in CSS — a Deep Navy box with a `clip-path` cutting two opposite corners (echoes a vehicle emblem), containing the text "YSLK" (inherits ink/paper colour depending on context) with the exclamation mark forced to Sunshine Yellow via a `.bang` span. **No real logo file exists yet** — if one gets supplied, it replaces the `.logo-badge` CSS treatment in all 9 pages (18 files).

Imagery: every page has one or more `.img-placeholder` (standalone) / `.yslk-img-placeholder` (embed) blocks — a dashed turquoise-border box with an inline SVG icon and a mono-font instruction label saying exactly what photo belongs there and why it can't be stock. These replaced an earlier hero-background-photo-with-scrim implementation that existed briefly before this rebrand — that approach is gone; the current pattern is always an in-flow placeholder block, never a background image behind text. **Do not fill these with generic stock photography** — real, authentic South African photography needs to be sourced and licensed separately; that's explicitly out of scope for this repo until the user provides it.

## File manifest (all present, all rebranded)

| Page | Standalone | WordPress embed |
|---|---|---|
| Home | `index.html` | `wordpress-embed.html` |
| The System | `the-system.html` | `the-system-wordpress-embed.html` |
| Book an Audit | `book-audit.html` | `book-audit-wordpress-embed.html` |
| Product: Audit | `product-audit.html` | `product-audit-wordpress-embed.html` |
| Product: Website | `product-website.html` | `product-website-wordpress-embed.html` |
| Product: Meta | `product-meta.html` | `product-meta-wordpress-embed.html` |
| Product: Google | `product-google.html` | `product-google-wordpress-embed.html` |
| Product: SEO & Visibility | `product-seo.html` | `product-seo-wordpress-embed.html` |
| Product: Growth Retainer | `product-growth.html` | `product-growth-wordpress-embed.html` |

`product-meta.html` / `product-meta-wordpress-embed.html` is the canonical worked-example template — its top comment documents exactly what to swap (breadcrumb, status label/colour, H1, sub, chips, tier count) to make a new product page. The other five product pages were generated from it and are functionally identical in structure/CSS, different only in copy and tier count (Audit and Growth Retainer use a single centered offer card via the `.tier-grid-single` / `.yslk-tier-grid-single` modifier class instead of the 3-column grid).

`images/hero-placeholder.svg` exists in the repo but is **currently unreferenced** by any page — it was built for the old hero-background-image approach that this rebrand replaced with the in-flow `.img-placeholder` pattern. Safe to ignore or delete; nothing links to it anymore.

There is no `wireframe.html` in this repo — that filename was mentioned in a separate context/session and never existed here.

## Known gaps to close

- **WordPress slugs are placeholders.** Every `*-wordpress-embed.html` file's nav/footer/CTA links point at guessed slugs (`/book-audit/`, `/the-system/`, `/services/{slug}/`). Search each file for these and the `<!-- TODO -->` comments, and swap for the real published WordPress page URLs before going live.
- **Book an Audit form has no backend.** `book-audit.html` / `book-audit-wordpress-embed.html` render a plain `<form>` with no `action`/handler. A `TODO` comment marks where to wire it to Fluent Forms, WPForms, Formspree, or similar.
- **All pricing is a placeholder.** Every tier card shows `From R[ ] · once-off` (or `· per month` for the Growth Retainer). Real pricing needs to be set before publishing.
- **No real logo asset.** See Brand system section above.
- **No real photography.** Every `.img-placeholder` block is unfilled by design.

## A CSS gotcha worth knowing before touching the embed files

Every `*-wordpress-embed.html` scopes a normalize rule as `.yslk-site p{margin:0;}` — that's a class+element selector, specificity (0,1,1). If you ever add a new paragraph-based component that needs a non-zero or `auto` margin (e.g. a new `.some-new-sub{margin:0 auto 20px;}`), a **single-class selector alone is specificity (0,1,0) and will silently lose to the reset** — the margin will just not apply, with no error, no warning, nothing in the console. This has already caused a real, hard-to-diagnose bug once in this project (a hero subheading that wouldn't center no matter what got tried, screenshots looked "close enough" and gave false confidence).

The fix, already applied everywhere it's needed in the current files (search for `.yslk-hero .yslk-hero-sub`, `.yslk-hero .yslk-hero-cta-note`, `.yslk-system .yslk-system-sub` as the three existing examples): **always write the selector as a two-class compound** (parent-section-class + component-class), which gives specificity (0,2,0) and safely beats the reset regardless of source order. Do this for any new component going forward, don't rely on ties/source-order.

Corollary on verification: don't trust a screenshot or a visual glance to confirm a CSS layout claim. Use a headless browser and read real `getBoundingClientRect()` / `getComputedStyle()` values (Playwright is available in this environment: `NODE_PATH=/opt/node22/lib/node_modules node -e "..."` with `chromium.launch({ executablePath: '/opt/pw-browsers/chromium' })`). That's the only method that caught the bug above; screenshots repeatedly did not.

## Related documents (mentioned by the user, not present in this repo)

- `YSLK_Business_Plan_Proposal.docx` — full business plan and partnership proposal: positioning, product ladder, target market, pricing framework, phased roadmap, brand kit, messaging pillars, open partnership questions.
- `YSLK_Audit_Engine_Technical_Spec.md` — a separate, larger feature: an internal tool that automates the Audit product itself (OAuth into Google/Meta, runs a rule engine against a launch-manual checklist, generates the gap report). This is a distinct build track, sequenced *after* the marketing site is stable. Not part of this repo.

## Suggested next steps

1. Get the real logo asset and swap it in for the `.logo-badge` CSS treatment across all 9 pages.
2. Set real pricing, replacing every `R[ ]` placeholder.
3. Swap every WordPress placeholder slug/href for the real published page URL, and wire the Book an Audit form to a real handler.
4. Source and license real, authentic South African photography for the `.img-placeholder` slots — don't block anything else on this.
5. Publish each `*-wordpress-embed.html` into its matching WordPress page's Custom HTML block.
6. Once the site is live and stable, pick up the Audit Engine build as its own separate track.
