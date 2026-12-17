# Product Requirements Document: Hone & Edge Knife Shop

- Repository: `w0027-hone-and-edge`
- Concept: Japanese kitchen knife and sharpening shop
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Sharp industrial editorial with cool steel paper, ink panels, hinoki handles, and vermilion edge accents

## 1. Product Summary
Hone & Edge is a design stock Japanese kitchen knife shop with a knife catalogue, sharpening guide, visit details, bench journal, and blade tray.

## 2. Goals
- Present knives with steel, blade, handle, and length facts.
- Teach basic sharpening and knife care.
- Support a blade tray, saved favourites, and quick look.
- Create a sharp, authored industrial editorial identity.

## 3. Non-Goals
- No user accounts, payments, or backend service in v1.
- No third-party booking, ticketing, or e-commerce API integrations.

## 4. Target Audience
Home cooks, chefs, and knife enthusiasts looking for honest guidance and well-chosen kitchen blades.

## 5. Brand and Visual Direction
Cool steel paper and ink black panels, hinoki wood, vermilion accents, Big Shoulders Display headlines with IBM Plex Sans body copy, tick-mark rules, and precise specification layouts. This repository ships a bespoke `src/styles/site.css` with no shared stock template stylesheet.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, journal preview, and visit call to action |
| `pages/knives.html` | The knife wall catalog with search, filters, and blades |
| `pages/knives/<slug>.html` | Eight detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Four full journal articles |
| `pages/sharpening.html` | Sharpening |
| `pages/visit.html` | Visit |

## 7. Content Model
- Catalog item: id, name, category, price, unit, badge, short copy, description, notes, story, four fact pairs (Steel, Blade, Handle, Length), three detail sections, tint, and Three.js model metadata.

## 8. MVP Features
- Home, catalog, eight detail pages, journal index and four articles, and 2 info pages.
- Live search, category filters, empty state reset, quick look modal with focus trap, favorites, and persistent blade tray drawer.
- Eight procedural Three.js renders screenshotted through headless Chromium and optimized to 720px PNGs.
- Automated Playwright coverage and sealed 100/100 visual verification evidence.

## 9. Interaction and State
- Storage prefix: `hone-and-edge` for favorites and blade tray state in localStorage.
- Modal and drawer trap focus, close on Escape, and restore focus on close.

## 10. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, live status region, and zero automated axe violations.
- Images use intrinsic dimensions, lazy loading below the fold, and compressed optimized PNG renders.

## 11. Technical Constraints
- Static HTML, modular CSS, and classic deferred JavaScript through `window.HoneEdgeApp`.
- Works from `file://` and from an unprivileged nginx container with dynamic 50% host resource caps.
- Pinned dependencies: `@axe-core/playwright` 4.14.1, `@playwright/test` 1.65.2, `three` 0.187.0.

## 12. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated checks, and sealed verification evidence are implemented in v1. Verification package: `tests/verifications/tasks/task-002-hone-and-edge/VERIFICATION.md`.
