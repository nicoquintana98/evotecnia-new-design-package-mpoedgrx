# Evotecnia App UI Kit

Applied interface kit for Evotecnia-branded digital-transformation and support workspaces.

## Structure

- `index.html` — runnable browser entry that loads `../../colors_and_type.css`, React, ReactDOM, Babel, and the component files.
- `components/App.jsx` — composes the full app shell.
- `components/Sidebar.jsx` — logo, primary navigation, and support card.
- `components/AssistantsList.jsx` — service/workstream rail for transformation fronts.
- `components/ChatArea.jsx` — main diagnostic workspace with KPIs, thread, and composer.
- `components/MessageBubble.jsx` — client/Evotecnia message pattern.
- `components/InputBar.jsx` — editable requirement input and CTA.

## Usage workflow

1. Read `../../DESIGN.md` for canonical rules.
2. Load `../../colors_and_type.css` before component styles.
3. Keep Montserrat for shell labels, headings, and actions; keep Roboto for body and input text.
4. Replace sample content with project-specific service, support, or transformation copy.
5. Preserve official logo files from `../../assets/` and choose variants by contrast.

## Design notes

This kit models a realistic Evotecnia product surface: a client-facing operational diagnostic workspace. It includes domain modules for transformation fronts, integration/status tracking, KPIs, a support thread, and an editable requirement composer. It is intentionally app-like, not a marketing page.

## Source basis

The kit is based on the Evotecnia identity manual and `context/source-context.md`. No product repository was linked, so component behavior is derived from documented brand/product context rather than copied application source.
