# GSO Temporary Maintenance Page

Standalone, temporary **maintenance page** for **Growth Systems Online (GSO)**,
intended to be served from **GitHub Pages** while the main website is briefly
unavailable.

This is a **minimal, separate** repository. It contains **only** the public
static site + the deployment workflow. **No operational documentation, no
infrastructure details, no DNS/Cloudflare/Odoo/email/payment configuration, no
secrets, tokens or credentials are included.**

## Contents

```
.github/workflows/pages.yml   GitHub Pages (Actions) deployment
site/index.html               maintenance page
site/styles.css               self-contained styling (mobile-first, responsive)
site/404.html                 self-contained custom not-found page
site/.nojekyll                disable Jekyll processing
```

## What it is

- **Self-contained static HTML + CSS.** No build step, **no JavaScript
  required**, no external assets, **no third-party requests**, no backend.
- **Independent** of any website backend / database / home server / that
  server's internet connection. Only needs GitHub Pages (or any static host).
- **Responsive, mobile-first, accessible** (skip link, semantic landmarks,
  visible focus, high contrast, `prefers-reduced-motion`, print styles),
  `noindex`.
- `mailto:` contact CTA. Works without any app server.

## Branding

- Black & white foundation; **GSO yellow accent `#FFB300`–`#FFB81C`**.
- Modern, minimal, professional; clean system typography; generous spacing.
- **GROWTH SYSTEMS ONLINE**. **Less Admin. More Growth.**

## Content

- `GROWTH SYSTEMS ONLINE`
- H1: **We're moving things forward.**
- "We're making a few changes behind the scenes."
- "Our website will be back shortly. In the meantime, you can still get in touch."
- **Contact:** `contact@getgso.com`, `support@getgso.com`, `accounts@getgso.com`
- **Less Admin. More Growth.**
- Simple contact/enquiry CTA.

## Local preview

```bash
python -m http.server 8000 --directory site
# open http://localhost:8000
```

## GitHub Pages deployment

1. Push this repository to GitHub (default branch `main`).
2. **Settings -> Pages -> Source: GitHub Actions.** No secrets required for a
   public static site.
3. The included `.github/workflows/pages.yml` publishes `site/` on push to
   `main` or manual `workflow_dispatch`.
4. Test on the **`github.io`** address first. **No custom domain is configured
   by this repository**, and no DNS needs to change.

## No secrets

This repository intentionally contains **no** secrets, tokens, credentials, or
private infrastructure details. Operational/runbook documentation is kept out of
this public site.
