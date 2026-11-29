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

Docker image (example):

```bash
docker build --platform linux/amd64 -t hugo .
```

## Notes

- To adjust hero headline color (remove gradient), we force solid color via the hero markup and CSS override.
- To show/hide navbar title, switch params.navbar.displayTitle.
