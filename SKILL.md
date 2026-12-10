---
name: huidu-skill
description: 把 Agent 变成一名「灰度」风格的研报设计师。当用户需要做数据密集型报告页、AI 评测榜单、benchmark 基准页、投研报告、白皮书、数据看板、技术审计页、实验结果页、FAQ 文档页，且希望呈现「纯黑白 + 灰度数据编码 + 高密度排版 + 共享边框表格感」的极简克制风格时启用本技能——零彩色、默认不做深色模式；用 rgba(0,0,0,0.12 + 比值×0.78) 的灰度浓度编码数据强弱，超过 0.55 自动反白；13px 正文 + 1.5 行高 + 1200px 宽 + ch 单位限宽；字号越大字距越紧（负字距）；卡片组共享一个外框、内部只用单边线，永不出现双线；等宽字体只给数字并用 tabular-nums 对齐；动效只在状态变化时触发（160-240ms）。视觉参考：agentmoneybench.com。涵盖：benchmark 评测页、leaderboard 排行榜、灰度热力图、条形图表格、折叠式方法论与 FAQ、投研数据报告、A/B 实验结果陈列、中英文站点。触发词：灰度风格、灰度.skill、huidu、黑白研报、纯黑白网站、数据密集报告、benchmark 页面、评测榜单、leaderboard、热力图、研究报告网页、白皮书网页、技术审计页、实验记录、数据文档、monochrome report、grayscale heatmap、pure black and white、research document style、agentmoneybench、Plex Sans、tabular nums、density typography、negative letter spacing、shared border grid。
license: MIT
compatibility: 纯 HTML/CSS/JS 技能，无运行时依赖；可选 CDN 字体（Google Fonts: IBM Plex Sans / IBM Plex Mono / Noto Sans SC）；兼容 Claude Skills / WorkBuddy / OpenClaw / Hermes / SkillHub。
metadata:
  chinese-name: 灰度.skill
  author: OPC-Studio
  version: 1.0.0
  category: web-design
  reference_site: https://agentmoneybench.com
  style_positioning: "Monochrome research document - grayscale data encoding + hairline shared borders"
  language_support: "EN + ZH (with rebuild rules)"
  target-platforms:
    - claude-skills
    - workbuddy
    - openclaw
    - hermes
    - skillhub
  mcp-server: none
  tags:
    - grayscale
    - monochrome
    - web-design
    - benchmark
    - research-report
    - data-dense
    - heatmap
    - leaderboard
    - typography
    - tabular-nums
    - shared-border
    - documentation
    - html
    - css
agent_created: true
---

# huidu-skill · 灰度

A web design style skill: **"monochrome research document"** — the page is treated as a publishable research paper, not a marketing site. Pure black/white/grayscale; data strength encoded by ink density; information density over airiness; shared hairline borders instead of separate cards. Visual reference: agentmoneybench.com.

The core bet: **every visual resource is spent on conveying information, none on decoration.** Color encodes intensity. Letter-spacing encodes hierarchy. Density signals credibility. Borders form a continuous table. Animation only reports state changes.

---

## When to Use

Activate when the user requests any of the following, AND the desired aesthetic matches above:

- Build a **benchmark / evaluation leaderboard** page (AI model rankings, cost comparisons, task success rates)
- Build a **research report**, **whitepaper**, **technical audit**, or **experiment results** page
- Build a **data-dense documentation** site with tables, FAQs, methods, and evidence trails
- Build an **investment research** data page where credibility matters more than delight
- Convert an existing page to "纯黑白 / 更严谨 / 像研报 / 学术一点 / 数据感更强"
- The user explicitly references agentmoneybench.com, Bloomberg terminal, academic papers, or annual reports as a design reference
- The user wants a page that looks "严肃、可信、信息量大"

**Do not activate** for: consumer products, entertainment, children, luxury, lifestyle, or anything that needs warmth and emotion. The style reads cold and authoritative by design.

**Differentiation from sibling skills** (pick one, do not blend):

| Skill | Style | Choose it when |
|---|---|---|
| `huidu-skill` 灰度 (this) | 纯黑白 + 灰度数据编码 + 共享边框 | Benchmarks, research reports, data documents |
| `blueprint-skill` 蓝图 | 直角网格 + 单一强调色 + 开发者工具感 | Dev tools, SaaS, product matrices, docs home |
| `gazette-skill` 公报 | 衬线报纸 + 报头 + 金融数据密度 | Finance editorials, rankings, research narratives |
| `helvet-skill` 瑞士风 | Swiss Style 杂志信息图 | Infographics, posters, one-page essays |
| `panda-skill` 熊猫 | 双色 SaaS 反色 | Bolder, higher-contrast marketing pages |
| `nocturne-skill` 深空 | 暗色终端 + 琥珀金 | Dark-mode-first tech sites |

**The key distinction from `blueprint-skill`:** blueprint is *product-page* minimalism (16px body, one accent color, serif italic headline, independent cards). huidu is *research-document* minimalism (13px body, zero color, negative-tracking sans headline, shared-border tables). If the output is selling something, use blueprint. If the output is proving something, use huidu.

---

## Style Snapshot

**The seven iron rules.** Break any one and the style collapses:

1. **Zero colors.** Only `#000000`, `#ffffff`, and grays. Default: no dark theme (`color-scheme: light`). An optional accent switch is OFF by default and, when enabled, may color exactly one element — never the heatmap.
2. **Encode data in ink density.** Heatmap cell opacity = `0.12 + ratio × 0.78`. When ratio > 0.55, invert the text to white. No red/green emotional signaling.
3. **Density is credibility.** Body 13px / line-height 1.5; container 1200px; paragraph measure in `ch` units (68ch, 72ch, 90ch), not px.
4. **Negative tracking that scales with size.** H1 `-.01em`, lede `-.015em`, headline `-.025em`. Bigger text gets tighter.
5. **Shared borders, never double lines.** One `border:1px solid ink` on the group; internal cells use `border-left` only; `:first-child` has no left border.
6. **Mono only for numbers.** IBM Plex Sans for prose; IBM Plex Mono for numbers, IDs, metadata, hashes. `font-variant-numeric: tabular-nums` everywhere numbers align.
7. **Functional motion only.** 160-240ms opacity/translate transitions on sorting, expand/collapse, and view switches. Nothing moves when nothing changed.

**Palette (the whole thing).**

| Token | Value | Role |
|---|---|---|
| `--bg` | `#ffffff` | Page |
| `--ink` | `#000000` | Primary text, structural 2px rules |
| `--muted` | `#6b6b6b` | Secondary text, metadata |
| `--rule` | `#e4e4e4` | Internal 1px dividers |
| `--tile` | `#f5f5f5` | Hover, chart tracks, light fills |
| — | `#222` / `#333` / `#444` | Hand-tuned grays for running text and footnotes |

**Typography.**

- Sans: `IBM Plex Sans` — all prose, labels, buttons
- Mono: `IBM Plex Mono` — numbers, rankings, IDs, monetary values, code
- No serif anywhere. This is a document, not a newspaper.

**Two-level rule system.**

- **2px solid ink** — structural boundaries: header bottom, footer top, facts box, pitch band, offer top rules
- **1px gray / 1px ink** — internal divisions: table rows, card interiors, group headers

**Layout spine.**

```
header (2px bottom rule) → h1 22px + nav.meta 12px
intro  [main 1fr | facts 330px black-framed definition list]
section  findings (shared-border highlight cards)
section  wasted    (bar-chart table: number + 10px track)
section  leaderboard (sortable table, grouped headers, tabular-nums)
section  pitch     (2px top + bottom rules, emphasized claim)
section  traps     (grayscale heatmap table)
section  failures  (two more heatmaps)
section  examples  (details/summary evidence rows)
section  method    (collapsible notes)
section  faq       (details/summary, +/− markers)
footer (2px top rule)
```

The narrative order is an argument chain: finding → waste → ranking → trap → failure → evidence → method → FAQ. Reuse this skeleton when building any report.

---

## Workflow

### 1. Decide accent policy

Default **strict monochrome**. Only enable the optional accent if the user explicitly asks for a brand color. When enabled:
- define exactly one `--accent` variable
- use it in **one** place only (a key claim marker or a single link)
- keep the heatmap and all data encodings grayscale — mixing hue into data destroys the style's credibility

### 2. Confirm language

- **English** → use the stack directly.
- **Chinese** → **MUST read `references/localization-zh.md` first.** IBM Plex has no CJK glyphs; 13px is too small for Chinese; `ch` units and negative tracking need recalibration.

### 3. Load the full design system

Read `references/design-system.md`: palette, type scale, `ch`-based measures, spacing, shared-border technique, two-level rules, heatmap formula, responsive breakpoints.

### 4. Load component recipes

Read `references/components.md` for 8 copy-paste recipes:
1. Header with 2px rule and meta nav
2. Intro split with black-framed facts box
3. Shared-border highlight cards
4. Bar-chart table cell
5. Grayscale heatmap with JS formula
6. Sortable leaderboard table
7. Details/summary evidence row
8. Footer with 2px rule

### 5. Use the starter template

Copy `assets/starter-template.html`. It contains the full variable system, the optional accent switcher (off by default), every component wired into a report-like page, and the heatmap JS.

### 6. Validate output

- [ ] CSS contains no color hex outside the neutral ramp (unless accent was explicitly enabled, in which case exactly one `--accent`)
- [ ] No dark theme variables by default (`color-scheme: light`)
- [ ] Heatmap opacity follows `0.12 + ratio × 0.78`; high values invert text
- [ ] Body is 13px / 1.5; measures use `ch` units
- [ ] Headlines use negative letter-spacing that increases with size
- [ ] Card groups share one outer border; no double lines anywhere
- [ ] Mono font appears only on numbers / IDs / metadata; `tabular-nums` applied
- [ ] Only 2px structural and 1px internal rule weights
- [ ] Motion limited to 160-240ms functional transitions
- [ ] `text-wrap: balance` on headings, `text-wrap: pretty` on prose
- [ ] For Chinese: followed `references/localization-zh.md`

---

## Key Anti-Patterns

- **Adding red/green status colors** — instant loss of the style's core discipline. Encode intensity in grayscale.
- **Using a dark theme by default** — the reference explicitly rejects it. White is part of the identity.
- **Rounded corners or soft shadows** — the style is a printed document, not a card UI.
- **Independent card boxes side by side** — produces double lines and destroys the table feel. Share the border.
- **Using mono for body text or UI** — mono is for numbers. Nothing else.
- **Positive letter-spacing on large headlines** — reads as poster design, not print typography.
- **Full-width paragraphs** — the `ch` measure is what makes dense text readable.
- **Decorative animation** — entry fades, scroll reveals, bouncing hovers are all forbidden. Only state-change feedback.
- **2px lines everywhere** — reserve 2px for structural breaks; internal divisions must be 1px.
- **Accent color in the heatmap** — mixing hue into data encoding breaks comparability.

---

## File References

- `references/design-system.md` — full token spec, heatmap math, type scale, spacing, breakpoints
- `references/components.md` — 8 copy-paste HTML/CSS/JS recipes
- `references/localization-zh.md` — Chinese rebuild rules (mandatory for ZH)
- `assets/starter-template.html` — complete single-file report with accent switcher
- `assets/reference-og.png` — reference site OG image

---

## Version History

- **v1.0.0** — initial public release: 7 iron rules, monochrome palette with optional accent switch, grayscale data encoding formula, 8 components, starter template, ZH rebuild rules.

---

## Adaptation Notes

- **Why it works:** it removes the browser's usual "app" signals (shadows, colors, rounded corners) and borrows authority from print — academic papers, annual reports, terminal readouts. The reader treats the content as evidence rather than marketing.
- **Perfect for investment research.** Dense tables, verifiable numbers, no emotional color. The audience is there to extract conclusions, not to be delighted.
- **Mobile:** tables scroll horizontally (`overflow-x:auto; min-width` on the table) instead of reflowing into cards — preserving column alignment is more important than avoiding the scroll.
- **Pairing:** with `blueprint-skill` for the product homepage and `huidu-skill` for the research/benchmark subpage — the two are complementary when a product needs both a front door and a proof document.

---

## Naming Note

Named `huidu` (灰度 / grayscale) because ink density — not color, not shape — is the style's entire information channel. It is a general style identity; agentmoneybench.com is credited in `metadata.reference_site` as the primary visual reference.
