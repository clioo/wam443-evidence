# WAM-443 — mobile drawer «Más» alignment evidence

Before/after captures for Plane WAM-443 / issue #1428.

Scenario: authenticated app shell at `/dashboard`, dark theme, with the pending
badges populated (7 quotes + 3 tasks). The phone capture opens the hamburger
drawer from the bottom navigation's «Más» tab.

- `wam443-before-mobile-390-dark.png` — baseline `10381275`, 390×844.
- `wam443-after-mobile-390-dark.png` — branch `07ae61ad`, 390×844.
- `wam443-before-desktop-expanded-dark.png` — baseline, 1440×900, expanded rail.
- `wam443-after-desktop-expanded-dark.png` — branch, 1440×900, expanded rail.
- `wam443-before-desktop-collapsed-dark.png` — baseline, 1440×900, collapsed rail.
- `wam443-after-desktop-collapsed-dark.png` — branch, 1440×900, collapsed rail.
- `wam443-mobile-menu-mas.webm` — Playwright run of `apps/web/e2e/mobile-menu-mas-alignment.spec.ts`.
