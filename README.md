# bionpact_site_prod

production site for **BionPact Pte Ltd** — GitHub Pages.

| | |
|---|---|
| Custom domain | `www.bionpact.com` |
| Pages source | branch `main`, folder `/` (root) |
| Static build | none (plain HTML/CSS/JS) |

This repo is a **fork** of `bionpact_site_beta`. Never force-sync — the `CNAME`
files deliberately differ between beta and prod.

## Editing

Push to `main`, or open a feature branch and PR. Pages redeploys automatically.

## Domain setup

The `CNAME` file in the repo root pins the custom domain — do not delete it.
DNS records required for `www.bionpact.com` are documented in
`bionpact_dns_config.pdf` (A records for the apex, `bionpact-pte-ltd.github.io`
CNAME for `www`), then enable **Enforce HTTPS** under Settings → Pages.
