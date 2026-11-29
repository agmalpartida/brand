# albertogalvez.com — Personal Brand (Hugo + Hextra)

[![Create and publish a Docker image](https://github.com/agmalpartida/brand/actions/workflows/dockerimage.yaml/badge.svg?branch=published)](https://github.com/agmalpartida/brand/actions/workflows/dockerimage.yaml)

Personal brand site powered by Hugo using the Hextra theme (via Hugo Modules). Custom hero, portfolio section, GitHub/LinkedIn icons, and site-wide JetBrains Mono font.

## Requirements

- Hugo Extended (recent version)
- Go toolchain (for Hugo Modules)

## Quick start (dev)

```bash
cd /Users/alberto/Git/personal/brand
hugo mod init brand       # first time only
hugo mod get              # fetch hextra
hugo server -D
```

If you prefer vendored modules (offline):

```bash
hugo mod vendor           # writes to _vendor/
# or copy from mydocs (already vendored)
cp -R ../mydocs/_vendor ./_vendor
hugo server -D
```

## Theme and navigation

- Theme is provided via module import:
  - config.toml → [module.imports] github.com/imfing/hextra
- Navbar: Portfolio + GitHub + LinkedIn. Title hidden with params.navbar.displayTitle = false.

## Landing page (hero)

- content/_index.md uses Hextra shortcodes:
  - hextra/hero-container, hextra/hero-headline, hextra/hero-subtitle, hextra/feature-grid
- Page title is suppressed by using empty front matter title: "".
- Buttons with icons: local override at layouts/_shortcodes/hextra/hero-button.html adds an optional icon="..." param.

Example usage in content/_index.md:

```md
{{< hextra/hero-button icon="briefcase" text="View Portfolio" link="/portfolio/" >}}
{{< hextra/hero-button icon="linkedin"  text="LinkedIn"       link="https://www.linkedin.com/in/agmalpartida/" >}}
```

## Portfolio content

- Section at content/portfolio with sample demo architectures:
  - event-driven-analytics.md
  - edge-llm-observability.md

## Fonts (JetBrains Mono)

- CSS: assets/css/custom.css sets JetBrains Mono site-wide (same as mydocs).
- Fonts are self-hosted under static/fonts/jetbrains-mono/ (woff2 files).

## Build

```bash
hugo --minify
```

## CI/CD — CircleCI → Cloudflare Pages (custom domain)

Flow:
```
Developer ── git push (main)
      │
      v
GitHub repo  ─────────────▶  CircleCI workflow (deploy_site)
                               ├─ build (cimg/go:1.22)
                               │    - Install Hugo 0.168.0 (extended)
                               │    - hugo mod get && hugo --minify
                               │    - Persist public/
                               └─ deploy (cimg/node:22.12)
                                    - sudo npm i -g wrangler
                                    - wrangler pages deploy public \
                                      --project-name "$CF_PAGES_PROJECT" \
                                      --branch "$CIRCLE_BRANCH" \
                                      --commit-hash "$CIRCLE_SHA1"
                                              │
                                              v
                                   Cloudflare Pages project
                                              │
                                              v
                                   albertogalvez.com (custom domain)
                                   CNAME → your pages.dev hostname
```

Setup:
1) Cloudflare Pages project: create once in Cloudflare; attach your custom domain (albertogalvez.com).
2) Cloudflare API Token: scope Pages:Edit (and Account:Read). Copy token value.
3) CircleCI Project → Settings → Environment Variables:
   - CF_PAGES_PROJECT = your Pages project name
   - CLOUDFLARE_API_TOKEN = <token>
   - (Optional) CLOUDFLARE_ACCOUNT_ID = <account id> (not required by wrangler pages deploy)
4) CircleCI runs on pushes to main. To test:
   - git commit --allow-empty -m "ci: test deploy" && git push origin main

Notes:
- Non‑interactive deploy is enforced (WRANGLER_NON_INTERACTIVE=true).
- We use wrangler v4.x; no --account-id flag is needed for Pages deploys.
- Production = main branch; other branches deploy as preview environments.
Docker image (example):

```bash
docker build --platform linux/amd64 -t hugo .
```

## Notes

- To adjust hero headline color (remove gradient), we force solid color via the hero markup and CSS override.
- To show/hide navbar title, switch params.navbar.displayTitle.
