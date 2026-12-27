# T-108 — Claude review (2026-12-27, PR #61): REWORK

CI is green. Review by reading the diff and `weekly-schedule-ui.js`; contrast computed from the CSS values. Tests and browser were not run by Claude.

1. **Blocker, dark theme:** `.journal-card,.lesson-card` keep `background:white`, while their titles become `#dce9f2` (contrast about 1.24:1). Classes, subjects, lessons and the home quick links are unreadable.
2. **Blocker, lost edits:** `hasUnsavedSettingsWork` compares DOM defaults and skips controls without `name`. The weekly grid selects and room inputs have no `name` and are redrawn from state, so the gear leaves the screen and drops unsaved cells without asking. Track dirtiness from screen state (loaded vs current, including copy day / copy semester). Check «Календар і дзвінки» too: its drafts are re-rendered as defaults.

Required: fixes plus behaviour tests (unsaved grid → confirm). Accepted otherwise: light theme values unchanged, settings links and return flow, sign-out flow (from the code).

Still open after that: 360 / ≥1024 px check and the owner's approval of the palettes.
