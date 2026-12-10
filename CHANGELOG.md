# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-09

### Added
- **SKILL.md** — main entry with agentskills.io frontmatter; seven iron rules; when-to-use / when-not-to-use; differentiation table against 5 sibling skills; explicit blueprint-vs-huidu distinction (product page vs research document); workflow + validation checklist + anti-patterns.
- **references/design-system.md** — full token spec:
  - 5-token monochrome ramp (`#ffffff` / `#000000` / `#6b6b6b` / `#e4e4e4` / `#f5f5f5`) plus hand-tuned `#222` / `#333` / `#444`
  - Optional accent policy: OFF by default, exactly one `--accent`, one element only, never in data encoding
  - IBM Plex Sans / IBM Plex Mono stack; 11-step type scale; negative tracking rule
  - `text-wrap: balance` / `pretty` and `white-space:nowrap` disciplines
  - `ch`-based measures (22ch / 28ch / 60ch / 68ch / 72ch / 90ch / 120ch)
  - Two-level rule system (2px structural / 1px internal)
  - Shared-border technique with responsive border-direction flip
  - **Grayscale data encoding formula** `0.12 + ratio × 0.78`, threshold `0.55` text inversion
  - Bar-cell anatomy (solid fill / translucent comparison / bracket marker)
  - Table spec: grouped headers, tabular numerals, 8px unicode sort arrows, horizontal scroll on mobile
  - Details/summary `+`/`−` pattern
  - Functional motion table (120/160/180/240ms)
  - 3 responsive breakpoints
- **references/components.md** — 8 copy-paste recipes:
  1. Sticky header with 2px rule and meta nav
  2. Intro split with headline + black-framed facts definition list
  3. Shared-border highlight cards
  4. Bar-chart table cell
  5. Grayscale heatmap + JS renderer
  6. Sortable leaderboard with 240ms row motion
  7. Details/summary evidence rows (FAQ and dense grid variants)
  8. Footer with 2px top rule
- **references/localization-zh.md** — Chinese rebuild rules:
  - 4 failure points (CJK glyphs, 13px too small, `ch` conversion, negative tracking)
  - Font stack EN-first / ZH-fallback
  - Chinese type scale: body 14px / line-height 1.75 / headline tracking capped at `-.01em`
  - `ch` conversion table (1 CJK glyph ≈ 2ch)
  - `text-wrap`, `nowrap`, kicker, `tabular-nums`, punctuation notes
  - 3 font-loading tiers (system / Google Fonts / CN CDN)
  - Heatmap header adaptation (allow CJK wrapping)
  - Self-check checklist
- **assets/starter-template.html** — single-file working report:
  - All 8 components wired into a complete research page
  - Grayscale heatmap renderer using the exact formula
  - Sortable leaderboard with WAAPI 240ms row motion and `prefers-reduced-motion` guard
  - Optional accent switcher fixed top-right, OFF by default, localStorage-persisted
  - Accent applied to exactly one element (pitch band left border)
  - Contains no `border-radius` / `box-shadow` / `gradient`
- **assets/reference-og.png** — reference site OG image

### Design Constraints
- Zero color hex outside the neutral ramp unless accent is explicitly enabled
- No dark theme by default (`color-scheme: light`)
- Data intensity encoded only in grayscale; never hue
- Shared borders only; no double lines
- Motion limited to functional state-change feedback
