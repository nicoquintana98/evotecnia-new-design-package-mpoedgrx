---
name: evotecnia-new-design
description: Use the Evotecnia New Design to create modern, trustworthy software-company websites, dashboards, app interfaces, decks, and product surfaces that preserve the official Argentine brand identity.
user-invocable: true
---

# Evotecnia New Design Skill

This is a reusable Claude Design-style skill package. Use this skill when generating artifacts for Evotecnia or for projects that must follow Evotecnia's official identity: institutional teal, bright teal, gray, Montserrat, Roboto, official logo variants, and a modern-but-trustworthy software-company posture.

## What's inside

Read these files before generating:

1. `README.md` — package guide, evidence summary, preview manifest, and reuse workflow.
2. `DESIGN.md` — canonical design rules for color, typography, spacing, layout, components, motion, voice, and anti-patterns.
3. `colors_and_type.css` — reusable CSS tokens, self-hosted font-face bindings, semantic variables, and base component classes.
4. `preview/` — focused review cards for colors, typography, spacing, depth, components, and brand assets.
5. `assets/` — preserved official logo variants and the identity manual PDF.
6. `fonts/` — self-hosted Montserrat and Roboto Latin WOFF2 files for offline/package-stable rendering.
7. `context/provenance/asset-inventory.md` — evidence and asset-copy notes.
8. `source_examples/` — future source-code example landing zone; currently documents that no repository code was linked.
9. `ui_kits/app/` — applied interface kit with reusable React components for an Evotecnia digital-transformation workspace.

No `build/` directory exists in this package version because no runtime icons were provided by the source evidence. `fonts/` is included with self-hosted Montserrat and Roboto WOFF2 files, so generated artifacts should not rely on remote Google Fonts at runtime.

## Source context

The package is backed by `context/source-context.md`, the uploaded Evotecnia identity manual, and official PNG logo variants. The source evidence defines:

- Evotecnia as an Argentine software company focused on integral technology solutions, operational optimization, administrative process improvement, and digital transformation.
- Brand values: innovation, evolution, responsibility, support, transparency, and continuous learning.
- Typography: Montserrat as primary identity typeface and Roboto as secondary screen/body typeface.
- Core colors: `#259591`, `#00BAB3`, `#545454`; complementary accents `#825DC7`, `#FEDD00`, `#005687`, `#E10600`, `#FF7500`.
- Logo constraints: use official variants only; do not recolor, distort, rotate, stretch, or add effects.

## When to use this skill

Use this skill for:

- Evotecnia website pages and landing pages.
- Software-service capability pages.
- Enterprise dashboards or operational tools branded for Evotecnia.
- Sales, onboarding, or implementation support interfaces.
- Slide decks or presentation visuals that must preserve Evotecnia's identity.
- Design-system extensions that need trustworthy technology-company UI.

Do not use it for unrelated brands or for experimental visual styles that conflict with the official manual.

## How to use

1. Start from `colors_and_type.css`; do not invent a parallel palette.
2. Use Montserrat for display, navigation, labels, and CTAs; use Roboto for body, forms, and data-heavy UI.
3. Use official logo files from `assets/`; choose full-color/dark variants on light backgrounds and white variants on dark backgrounds.
4. Build layouts with clean hierarchy, generous spacing, professional cards, teal accents, and software/process visuals.
5. Validate against `DESIGN.md` anti-patterns before shipping.
6. For app-like examples, reuse or adapt `ui_kits/app/components/` rather than starting from a generic mockup.
7. For review, open the focused cards listed in `README.md#preview-manifest`.

## Design system highlights

- Teal-led identity with restrained bright teal highlights.
- Professional, close, and reliable software-partner tone.
- Modular cards, process timelines, integration maps, and dashboard modules.
- Subtle depth and transitions; no neon or excessive motion.
- Official brand assets preserved as reusable package files.
