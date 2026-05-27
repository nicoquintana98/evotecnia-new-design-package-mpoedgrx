# Evotecnia New Design Package

Reusable Open Design package for generating Evotecnia-branded websites, dashboards, app interfaces, and sales/support surfaces. It preserves the official Evotecnia identity while giving future agents practical tokens, previews, assets, and an applied UI kit.

## Product Overview

## Product Context

Evotecnia is an Argentine software company that provides comprehensive technology and software-development solutions for organizations that need to modernize, optimize operations, and grow through digital transformation.

Source-backed context comes from:

- `context/source-context.md` — setup evidence and review contract.
- `assets/manual-de-identidad-evotecnia.pdf` — official identity manual.
- `assets/*.png` — preserved official logo, wordmark, and symbol variants.
- `context/provenance/asset-inventory.md` — notes for copied assets and evidence coverage.

The primary UI surfaces supported by this package are:

- Modern software-company websites and service pages.
- Lead-generation and consultation flows.
- Operational dashboards and implementation workspaces.
- Client support, transformation roadmap, and integration-health modules.
- Presentation or review surfaces that need official Evotecnia branding.

Core capabilities evidenced by the source material:

- Software development and comprehensive technology solutions.
- Digital transformation and modernization of operational/administrative processes.
- Client support, responsibility, transparency, and continuous learning.
- Strong identity reliance on institutional teal, bright teal, gray, Montserrat, Roboto, and official logo variants.

## Package contents

| Path | Purpose |
|---|---|
| `DESIGN.md` | Canonical rules for visual theme, color, typography, spacing, layout, components, motion, voice, and anti-patterns. |
| `SKILL.md` | Agent-usable skill entry with frontmatter and workflow guidance. |
| `colors_and_type.css` | Reusable token file with brand colors, semantic variables, self-hosted font-face bindings, type scale, spacing, radius, depth, and base classes. |
| `assets/` | Preserved official logo variants and identity manual PDF. |
| `fonts/` | Self-hosted Montserrat and Roboto Latin WOFF2 files used by `colors_and_type.css`. |
| `context/source-context.md` | Source evidence captured during setup. |
| `context/provenance/asset-inventory.md` | Provenance notes for preserved files and evidence gaps. |
| `preview/` | Focused review cards for tokens, typography, spacing, components, and brand assets. |
| `ui_kits/app/` | Runnable applied interface kit with modular React components. |
| `source_examples/` | Future landing zone for high-signal source-backed component examples; no repository code was linked in this version. |

No `build/` directory is included because the evidence did not include runtime installer/tray/app icons under a build-resource path. `fonts/` is now included so previews and future artifacts render Montserrat and Roboto without depending on Google Fonts at runtime.

## Preview Manifest

Keep this manifest synchronized with `preview/`.

| Preview path | What to inspect | Demonstrates |
|---|---|---|
| `preview/index.html` | Overview card linking every focused preview. | Package review entry, preserved logo usage, review navigation. |
| `preview/colors-primary.html` | Institutional palette and complementary accent discipline. | Manual-backed colors `#259591`, `#00BAB3`, `#545454`, `#825DC7`, `#FEDD00`, `#005687`, `#E10600`, `#FF7500`. |
| `preview/colors-theme-light.html` | Light software-company theme. | Neutral surfaces, teal CTAs, service/status modules, `colors_and_type.css` tokens. |
| `preview/colors-theme-dark.html` | Dark technical theme. | Dark surfaces, white logo file from `assets/`, bright teal highlight behavior. |
| `preview/typography-specimens.html` | Heading/body split. | Montserrat display roles and Roboto reading roles from the identity manual. |
| `preview/spacing-tokens.html` | Spacing scale. | 4/8/12 detail spacing, 16/24/32 component spacing, 48/64 section rhythm. |
| `preview/spacing-radius.html` | Radius rules. | 8px controls, 14px panels, 24px cards, pill CTAs. |
| `preview/spacing-shadows.html` | Depth and glow restraint. | Soft card shadow, raised panel shadow, restrained teal glow token. |
| `preview/components-buttons.html` | Action styles. | Primary CTA, secondary CTA, status pill using brand tokens. |
| `preview/components-inputs.html` | Form controls. | Roboto inputs, Montserrat labels, teal focus ring, practical form language. |
| `preview/brand-assets.html` | Real preserved brand files. | `<img>` references to `assets/evotecnia-imagotipo-full-color.png`, `assets/evotecnia-imagotipo-white.png`, `assets/evotecnia-isotipo-full-color.png`, and `assets/evotecnia-logotipo-dark.png`. |

## Reuse workflow

1. Read `DESIGN.md` first. It is the canonical rule document.
2. Import `colors_and_type.css` into the generated artifact or copy its `:root` tokens into the artifact's first style block.
3. Use logo files from `assets/`; never redraw or recolor the mark.
4. Open the focused previews in `preview/` to confirm the intended visual behavior before generating new work.
5. For app/workspace interfaces, start from `ui_kits/app/` and adapt the component roles.
6. Before shipping a new Evotecnia artifact, check the anti-patterns in `DESIGN.md` and keep complementary colors secondary.

## Source and evidence status

- GitHub repositories: none linked in `context/source-context.md`.
- Local code folders: none linked in `context/source-context.md`.
- Figma files: none linked in `context/source-context.md`.
- Brand resources: identity manual PDF and official PNG logo variants were provided and preserved.
- Runtime build assets: none provided, so `build/` is intentionally absent.
- Font files: `fonts/Montserrat-latin-500-800.woff2` and `fonts/Roboto-latin-400-700.woff2` are preserved for local/self-hosted rendering; `colors_and_type.css` binds them with `@font-face`.

## Provenance

Formalized by Open Design from candidate 53aebc42-2376-4958-9202-03f975232b99.
