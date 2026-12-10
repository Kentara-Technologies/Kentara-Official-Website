# Kentara Technologies — Website Technical Design Document

**Version:** 0.3\
**Date:** 10 December 2026\
**Status:** Working reference\
**Brand system:** Expressive Cyan\
**Website:** https://www.kentaratech.com

## 01 / Existing Implementation

### Existing architecture — verified from repository

A maintainable static multi-page corporate site, without a framework build pipeline. HTML documents share one CSS design system and light vanilla JavaScript. The public Products page is the sole approved addition for this iteration; Our Work is explicitly deferred.

**Logical flow:**

`Browser (HTML + Tailwind CDN + shared CSS)` → `Interaction (vanilla JavaScript)` → `Project enquiry (Formspree endpoint + dashboard)`

### Current file inventory

| Area | Existing files and responsibilities |
| --- | --- |
| **HTML pages** | `index.html`, `about.html`, `services.html`, `start-project.html`, `privacy.html`. |
| **Design system** | `assets/css/styles.css` CSS variables, grids, components and responsive states; `assets/js/tailwind-config.js` mirrors tokens. |
| **UI scripts** | `assets/js/main.js` for navigation, disclosure and motion; `assets/js/project-form.js` for enquiry validation, submission and results. |
| **Assets and SEO** | `assets/images/`, favicon files, `robots.txt`, `sitemap.xml`, canonical and social metadata. |
| **Testing** | `tests/ui-check.mjs` is included in the repository; run and verify against current local tooling before changing the site. |

### Existing project enquiry flow

1. **Input:** Seven fields + validation.
2. **Request:** AJAX `POST` to Formspree.
3. **Feedback:** Loading / error / success states.

Enquiries are reviewed in the provider dashboard and replied to manually. Do not add autoresponders or expose private keys. Retain existing privacy links and protect client-submitted information.

## 02 / Expansion Plan + Quality

### Current implementation scope — public Lotu introduction

| File / area | Requirement |
| --- | --- |
| **`products.html`** | Create a public Products page containing one approved Lotu logo, product introduction, two distinct planned booking categories, Kentara attribution, and a visible Coming Soon status. |
| **`index.html`** | Add a restrained standalone **Our Products** preview with a link to `products.html`; do not add Darling Nice or the Our Work teaser yet. |
| **`about.html`** | Connect **Beyond Client Work** to the new Products page without duplicating the product's entire description. |
| **Shared navigation** | Add Products to desktop nav, mobile nav and footers as appropriate; preserve logo, button sizing, responsive layout, link destinations and active states. |
| **Excluded** | Do not build or link `our-work.html` in this change; postpone Darling Nice homepage preview and any draft gallery or empty screenshot placeholders. |

### Public SEO / indexing

- Add accurate unique title, description, Open Graph tags and canonical `https://www.kentaratech.com/products.html`.
- Update `sitemap.xml` with Products only when the page is genuinely public.
- Use real logo alt text and correct internal links.
- Do not publish a fictional product URL, app launch date or service-coverage claim.

### Engineering safeguards

- Keep the existing static HTML + shared CSS + vanilla JS + Tailwind CDN architecture.
- Reuse CSS variables; avoid one-off overriding rules unless essential.
- Use an optimized transparent logo asset, preserving its original aspect ratio.
- Do not alter Formspree, enquiry fields, privacy handling or payment descriptions.

### Release checks

**Functional and visual**

- Desktop/mobile navigation and footer links work.
- Logo is intact and not stretched.
- Layout matches minimal Kentara design.
- Responsive screenshots and keyboard checks pass.

**Truthfulness and safety**

- Lotu clearly labeled Coming Soon.
- Repair and business services identified separately as planned.
- No Darling Nice content public.
- Existing site and form tests still pass.

> **Deployment:** The repository documentation identifies Vercel as the host; confirm current deployment configuration. Build on a dedicated Git branch, preview locally, inspect changes, and request approval before pushing, merging or deploying.
