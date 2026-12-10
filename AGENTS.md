# Kentara Technologies Official Website - Codex Instructions

This file applies to the repository root and all descendants. Read it and the three PDFs in `docs/` before making product/design changes. If PDFs cannot be parsed, use this file as the concise implementation baseline and ask for missing source details rather than guessing.

## Purpose and current architecture

Kentara's corporate website explains the company and services, establishes credibility, and receives project enquiries. The confirmed current site uses static HTML, shared CSS and vanilla JavaScript with a Tailwind CDN configuration. Important existing files:

- `index.html`, `about.html`, `services.html`, `start-project.html`, `privacy.html`
- `assets/css/styles.css` - source of Expressive Cyan CSS design tokens and component styles
- `assets/js/main.js`, `assets/js/project-form.js`, `assets/js/tailwind-config.js`
- `assets/images/` - approved brand and page imagery
- `sitemap.xml`, `robots.txt`, favicons, and `tests/ui-check.mjs`

Do not migrate frameworks or add a build system, backend, CMS, or dependencies for a simple content update.

## Documents (place in `docs/`)

1. `docs/Kentara_Website_Product_Brief.pdf` - purpose, target users, user journeys, content and release scope.
2. `docs/Kentara_Website_Visual_UX_Brief.pdf` - brand, typography, spacing, UI, product-brand relationship.
3. `docs/Kentara_Website_Technical_Design.pdf` - current stack, pages, integration, SEO, testing and release rules.

The current change request is **Lotu Products only**. The Darling Nice case study is explicitly deferred.

## Authorized change scope: Lotu Products introduction

- Create `products.html`, with a single, premium presentation of **Lotu**. Lotu is the correct official name; do not write Luto, Goto, or any alternative.
- Add **one concise, separate editorial "Our Products" preview** to the homepage, ideally after the existing process/approach section. Link to `products.html`. Do not make the homepage bulky or rearrange unrelated sections.
- Update the existing About-page "Beyond Client Work" section to link to `products.html` using a small, natural CTA. Keep About concise.
- Add Products to the desktop navbar, mobile menu and appropriate footers; preserve navigation behavior, spacing, active states and Start a Project CTA. Recommended navigation: Home, Services, Products, About; separate Start a Project CTA. Avoid duplicate CTA labels if practical without wider redesign.
- Add accurate `products.html` SEO metadata, canonical URL `https://www.kentaratech.com/products.html`, social preview data consistent with the site, and add it to `sitemap.xml` when the page is ready to publish.
- Preserve current Formspree project enquiry flow, user input fields, validation, success/error states, privacy policy, service accordions, Kentara Flex terms and existing scripts.

### Exact Lotu positioning

**Tagline:** Better connections. More opportunities.

**Short description:** "Lotu is an upcoming platform being developed by Kentara Technologies to help people in Nigeria discover, book and rebook skilled repair professionals and business service providers."

**Product distinction:** Lotu plans two distinct booking paths: **repair services** and **business services**. Do not present it as an unlimited marketplace for every kind of artisan. Use the customer-friendly phrase "skilled repair professionals and business service providers"; "repairmen" may appear in explanations if it improves clarity.

**Purpose:** Make connecting with these professionals easier and support more opportunities to find work and build lasting customer relationships.

**Status:** **Coming Soon**; no launch date, live booking claim, waitlist, signup form, early-access CTA, app UI screenshot, or nationwide service-availability claim.

**Kentara relationship:** Clearly label "A product by Kentara Technologies". The Products page represents parent-company product ownership, not a separate Lotu service website.

**Suggested Products page hierarchy:** editorial header -> one generous real Lotu logo presentation -> tagline -> concise explanation and the two planned service paths -> Kentara attribution -> Coming Soon. Aim for one focused page, not an artificially filled catalogue. There is no need for a separate `lotu.html` at this stage.

**Suggested homepage preview:** "Our Products" / "Lotu" / "Better connections. More opportunities." / one short introductory sentence / "Discover Lotu" linking to `products.html` / modest Coming Soon label.

## Approved logo asset

Before implementation, the user will supply the **real transparent Span Link bridge + Lotu wordmark**. Place it at:

`assets/images/products/lotu/lotu-logo.png`

Preserve the exact original shapes, wording, proportions, colors and transparency. Render with `object-fit: contain`; use accurate alt text. The Lotu identity uses muted jade `#68BDA2`, soft apricot `#F2C5A4`, off-white `#F7F8F7` and charcoal `#303B36`. Use these only inside the Lotu feature; keep Kentara's corporate framing dominant. If the asset is absent, do not invent or redraw the official logo. Report the missing asset and keep the page from deploying with a broken image.

## Kentara Expressive Cyan visual system

- Mist Gray `#F0F2F3`; White `#FFFFFF`; Soft Silver `#E3E8EA`
- Graphite `#20272B`; Slate `#57636A`; Signature Cyan `#0E7490`
- Cyan Mist `#B9DDE5`; Soft Border `#D4DDE1`
- Manrope for headings (usually weight 600); Inter for body/UI (400-600).
- Approx. 1160px content width; 8px spacing rhythm; generous desktop sections (104-136px), responsive mobile spacing; 12-16px card radii.
- Subtle transitions, accessible focus, reduced-motion support, clear contrast and optimized images.
- No metallic logo redraw, decorative buildings, heavy gradients, glowing effects, arbitrary animation or invented mockups.

## Explicitly out of scope until a later approval

**Do not** create or publish `our-work.html`, add Darling Nice to public navigation/sitemap, or show a Darling Nice preview on Home now. The user approved using Darling Nice as Kentara's first client case study but wants it **private until the React + Node.js/Express rebuild is completed** and screenshots, delivered features, and results are confirmed. A future task will address this. Do not publish a blank case-study gallery.

Do not change existing product enquiries, email addresses, marketing copy outside relevant product references, or deployment settings unless necessary to fix a demonstrable bug (and explain before doing so).

## Agent workflow and definition of done

1. Confirm `pwd`, repo root, branch, `git remote -v`, and working tree. Work only in the correct local checkout, not `.codex/.chatgpt-projects`.
2. Inspect current markup, CSS tokens, nav/footer copies, About section, sitemap, and page head metadata. Protect existing uncommitted work and use a feature branch where possible.
3. Implement a **minimal diff**. Reuse existing classes, sections, accessible HTML and shared styles rather than inventing a second design system.
4. Run the existing site locally and inspect Home, Products, About, Services, Start a Project and Privacy at desktop and mobile widths. Test nav, links, accordions and project form with appropriate non-live fixtures. Confirm no horizontal overflow.
5. Ensure a real Lotu logo asset is present, sized correctly, and recognizable. Verify Coming Soon wording everywhere. Check canonical, sitemap, social metadata and alt text.
6. Report changed files, verified tests, screenshots or preview URL if supported, and any unresolved issue. **Do not claim visual verification if no browser was used.**
7. Do not commit, push, merge, deploy or change production configuration without the user's approval.

No additional planning documents, decision registers, or separate code-generation frameworks are needed for this task.
