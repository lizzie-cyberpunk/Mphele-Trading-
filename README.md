# MPHELE TRADING PROCUREMENT COMPANY

Public website for MPHELE TRADING PROCUREMENT COMPANY, a South African building, construction, procurement and supply company based in Nigel, Gauteng.

## Website

The site is a self-contained static page in [`index.html`](index.html). It features the navy, light-blue, gold and white company identity, a completed school paving project, building and procurement services, an illustrative quotation planner, and an enquiry form that opens a draft in the visitor's email application.

## Preview locally

Open `index.html` in a browser. No build step or package installation is required.

## Publish

The workflow at `.github/workflows/pages.yml` publishes the site whenever changes are pushed to `main`. The custom domain is configured as `mpheletrading.co.za`.

Point the domain's DNS at GitHub Pages:

- Add A records for `@` to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`.
- Add a CNAME record for `www` to `lizzie-cyberpunk.github.io`.
- In the repository's **Settings → Pages**, enable **Enforce HTTPS** after DNS verification.

The site includes `robots.txt` and `sitemap.xml` for search crawlers. Submit `https://mpheletrading.co.za/sitemap.xml` in Google Search Console after the domain is live.

All quotation prices are illustrative only; actual pricing is confirmed in a formal written quotation.
