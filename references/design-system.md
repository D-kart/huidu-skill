# Huidu Design System

Complete token spec for `huidu-skill`. All values are read from the reference site's actual CSS (18.5KB) and JS (30KB), not guessed.

---

## 1. Design Philosophy

> The page is not a website. It is a publishable research document.

The style removes every browser-"app" signal — color, shadow, rounded corners — and borrows authority from print: academic papers, annual reports, terminal readouts. The reader treats the content as evidence rather than marketing.

| Conventional web | huidu |
|---|---|
| Accent color for actions | Grayscale intensity for data |
| Large type + airy whitespace | 13px dense type + `ch` measures |
| Independent rounded cards | Shared hairline borders forming one table |
| Decorative motion | 160-240ms state-change feedback only |
| Dark mode toggle | `color-scheme: light` by design, no toggle |

**The discipline:** every visual resource must carry information. If an element cannot be justified as encoding hierarchy, intensity, or state, remove it.

---

## 2. Palette

### The complete neutral ramp

```css
:root{
  --bg:    #ffffff;   /* page */
  --ink:   #000000;   /* primary text + structural 2px rules */
  --muted: #6b6b6b;   /* secondary text, metadata */
  --rule:  #e4e4e4;   /* internal 1px dividers */
  --tile:  #f5f5f5;   /* hover, chart tracks, light fills */
  color-scheme: light;
}
```

Additional hand-tuned grays appear in running text and footnotes: `#222` (intro prose), `#333` (descriptions), `#444` (small list items). These are not arbitrary — they tune perceived weight at different font sizes.

**There is no dark theme.** The reference states `/* White only, by design: no dark theme. */`. Do not add one unless the user explicitly overrides.

### Optional accent switch (OFF by default)

When the user explicitly requests a brand color, define exactly **one** accent variable and use it in **exactly one** place (a key claim marker or a single emphasized link). Never in the heatmap, never in tables, never in buttons.

```css
/* default — no accent at all */
:root{ --accent: var(--ink); }

/* only when explicitly enabled */
html[data-accent="cobalt"]{ --accent:#0047ab; }
html[data-accent="brick"] { --accent:#a63a28; }
html[data-accent="forest"]{ --accent:#0b6a3c; }
```

A single accent appearing once reads as an annotation. Multiple accents read as a marketing site — the style collapses.

---

## 3. Typography

```css
--sans: "IBM Plex Sans", "Helvetica Neue", Arial, sans-serif;
--mono: "IBM Plex Mono", ui-monospace, Menlo, monospace;

body{ font: 13px/1.5 var(--sans) }
.mono, .num{ font-family:var(--font-mono) }
.num{ font-variant-numeric: tabular-nums }
```

**No serif anywhere.** This is the decisive difference from `gazette-skill`. A research document uses neutral humanist sans, not newspaper serif.

### Type scale (11 steps, dense by design)

| Size | Weight | Tracking | Used for |
|---|---|---|---|
| 38px | 600 | `-.025em` | `.lede.headline` — the report headline |
| 24px | 500 | `-.015em` | `.lede` — section lead |
| 22px | 600 | `-.01em` | `h1`, `.pitch h2` |
| 20px | 500 | `-.01em` | `.waste-lede` — key finding |
| 16px | 400/600 | — | `.lead`, `.brandline`, `.findings-sum` |
| 15px | 600 | — | `.sub-h`, `.findings-h`, `.offer h3` |
| 14px | 400/600 | — | `.intro p`, `.faq summary` |
| 13px | 400 | — | body default, `.s1`, `.method-note summary` |
| 12.5px | 400/500 | — | table numbers, bar values, method prose |
| 12px | 400/500 | — | metadata, chips, facts values, footnotes |
| 11.5px | 500 | — | table headers, IDs |

**Tracking rule:** bigger text gets tighter. `-.01em → -.015em → -.025em`. Positive tracking on a headline reads as a poster; negative tracking reads as printed type.

### Modern wrapping (non-negotiable detail)

```css
h1, h2, h3, .waste-lede, .chip, .findings-sum{ text-wrap: balance }
p, li, dd, summary, blockquote{ text-wrap: pretty }
```

`balance` prevents a headline's last line from being a single word. `pretty` prevents orphan words in prose. Two lines of CSS, immediately visible improvement.

```css
.nb, .waste-lede b, .card b, .s1 cite, .brandline b, .pitch a, .cta{ white-space:nowrap }
```

Key phrases and numbers never break across lines.

---

## 4. Measure: use `ch`, not px

```css
.wrap{ max-width:1200px; margin:0 auto }
.lede.headline{ max-width:22ch }
.lede         { max-width:28ch }
.intro .lead  { max-width:60ch }
.s1           { max-width:62ch }
.intro p      { max-width:68ch }
.waste-why, .bridge, .pitch p { max-width:70ch }
.def p, .faq p, .query { max-width:72ch }
.track-desc, .cards-note, .method-note p { max-width:90ch }
.foot{ max-width:100ch }
.foot.fine{ max-width:120ch }
```

`ch` is the width of the `0` glyph. Unlike px, the line length stays constant in characters no matter how the font loads. For an English research document, 68-72ch is the sweet spot.

**Never let body text run full width.** The measure is what makes 13px text readable.

---

## 5. Spacing

| Token | Value | Applied to |
|---|---|---|
| body block padding | `28px 40px` | top / bottom |
| body side padding | `max(16px, env(safe-area-inset-*, 0px))` | notch-safe |
| intro padding | `24px 0` | `.intro` |
| section margin | `40px` | `.sec-head` top |
| section scroll offset | `80px` | `scroll-margin-top` |
| table cell | `7px 10px` | `th, td` |
| card | `12px 14px 14px` | `.card` |
| facts row | `8px 12px` | `.facts div` |
| footer | `56px` top margin, `16px` top padding | `footer` |
| intro grid gap | `24px 48px` | `.intro` |
| definitions grid gap | `16px 40px` | `.defs` |

---

## 6. Two-level rule system

```css
/* 2px — structural boundaries */
header{ border-bottom:2px solid var(--ink) }
footer{ border-top:2px solid var(--ink) }
.pitch{ border-top:2px solid var(--ink); border-bottom:2px solid var(--ink) }
.facts{ border:1px solid var(--ink) }  /* exception: framed data box */
.offer{ border-top:2px solid var(--ink) }

/* 1px — internal divisions */
.sec-head{ border-bottom:1px solid var(--ink) }
th, td{ border-bottom:1px solid var(--rule) }
.board thead tr.grp th{ border-bottom:1px solid var(--ink) }
```

Thick lines separate chapters. Thin lines separate rows. Confusing the two flattens the hierarchy.

---

## 7. Shared borders (the signature technique)

Never place independent cards side by side — that creates double lines. Wrap the group in one border and give internal items a single edge:

```css
.cards{ display:grid; grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
        border:1px solid var(--ink) }
.card { padding:12px 14px 14px; border-left:1px solid var(--ink);
        display:flex; flex-direction:column; gap:8px; min-width:0 }
.card:first-child{ border-left:0 }
```

Same pattern appears in `.fail-defs` / `.fail-group`, `.examples` / `.ex`, `.offers`, and `.seg` segmented controls. Once you see it, you see it everywhere on the site.

At narrower widths, convert the left borders to top borders and reset `:first-child`:

```css
@media (max-width:760px){
  .fail-group{ border-left:0; border-top:1px solid var(--ink) }
  .fail-group:first-child{ border-top:0 }
}
```

---

## 8. Grayscale data encoding (the core trick)

The heatmap uses ink density as its only scale:

```js
const alpha = k ? (0.12 + ratio * 0.78).toFixed(2) : 0;
const cls   = `c${k ? " hit" : ""}${ratio > 0.55 ? " hi" : ""}`;
return `<td class="${cls}" style="background:rgba(0,0,0,${alpha})">${k}/${n}</td>`;
```

```css
.heat td.c{ font-family:var(--mono); font-size:12px; text-align:center }
.heat td.c.hit{ font-weight:500 }
.heat td.c.hi { color:var(--bg) }   /* invert when the cell is dark enough */
```

| Ratio | Alpha | Result |
|---|---|---|
| 0 (empty) | 0 | white |
| low | 0.12 | faint gray |
| 0.55 | 0.55 | threshold — text flips to white |
| max | 0.90 | near-black |

**Why it works:** no hue means no emotional coding. Red does not scream "bad", green does not whisper "good". The reader compares magnitudes directly. This is how serious research visualizes data.

### Bar cells

```css
.barcell{ display:flex; align-items:center; gap:10px; min-width:190px }
.barcell .v{ width:44px; text-align:right; font-family:var(--mono); font-size:12.5px }
.bar{ position:relative; flex:1; height:10px; background:var(--tile); min-width:110px }
.bar i{ position:absolute; inset:0 auto 0 0; background:var(--ink) }
.bar i.value{ background:var(--muted); opacity:.45 }
.bar s{ position:absolute; top:-3px; bottom:-3px;
        border-left:1px solid var(--muted); border-right:1px solid var(--muted);
        text-decoration:none }
```

Two bars in one cell: solid black for the primary value, translucent gray for a comparison value, and a thin bracket marker (`s`) for a reference point. Three data layers, zero colors.

---

## 9. Table design

```css
table{ border-collapse:collapse; width:100% }
th, td{ padding:7px 10px; text-align:left; vertical-align:middle;
        border-bottom:1px solid var(--rule) }
th{ font-weight:500; font-size:11.5px; color:var(--muted); white-space:nowrap }
tbody th[scope="row"]{ font:inherit; color:inherit; white-space:nowrap }

.board thead tr.grp th{ font-size:11px; color:var(--ink); font-weight:600;
                        border-bottom:1px solid var(--ink); padding-bottom:4px }
.board thead tr.grp th[colspan]{ border-left:1px solid var(--rule) }
.board thead tr.cols th{ border-bottom:1px solid var(--ink) }
.board th.r, .board td.r{ text-align:right }
.board tbody tr:hover{ background:var(--tile) }

.board th[aria-sort="ascending"]::after { content:" ▲"; color:var(--ink); font-size:8px }
.board th[aria-sort="descending"]::after{ content:" ▼"; color:var(--ink); font-size:8px }
```

Sort arrows are 8px unicode characters — the smallest possible visual indicator. Row hover is a gray fill only. No stripes, no colored highlights.

**Mobile:** tables keep `min-width` (860px / 900px / 1080px) and scroll horizontally inside `.scroll{ overflow-x:auto }`. Preserving column alignment beats avoiding a scroll.

---

## 10. Details / summary folding

Three regions use the same pattern (`.method-note`, `.ex`, `.faq`):

```css
details summary{ cursor:pointer; list-style:none }
details summary::-webkit-details-marker{ display:none }
details summary::after{ content:" +"; font-weight:400; color:var(--muted) }
details[open] summary::after{ content:" −" }
```

A single `+` / `−` character is the entire affordance. No chevrons, no rotating icons.

---

## 11. Motion

Motion is functional only — it reports that something changed:

| Trigger | Duration | Effect |
|---|---|---|
| Table re-sort | 240ms | rows translateY(6px) → 0 |
| Board re-render | 180ms | opacity 0.5 → 1 |
| Expand / collapse | 160ms | opacity 0 → 1 |
| Hover (links, buttons) | 120ms | border-color / background-color only |

```css
a:focus-visible, button:focus-visible, summary:focus-visible{
  outline:2px solid var(--ink); outline-offset:2px
}
```

No entry animations, no scroll reveals, no hover scaling. When the page is still, nothing moves.

---

## 12. Responsive breakpoints

| Breakpoint | Change |
|---|---|
| ≥1101px | Headline drops its `ch` cap; each sentence sits on one line |
| 761–1100px | Four-column definition grid becomes two columns; left borders become top borders |
| ≤760px | Definition grid becomes one column; stacked borders; tables scroll horizontally |

---

## 13. Full variable block

```css
:root{
  --bg:#ffffff; --ink:#000000; --muted:#6b6b6b;
  --rule:#e4e4e4; --tile:#f5f5f5;
  --sans:"IBM Plex Sans","Noto Sans SC","PingFang SC",sans-serif;
  --mono:"IBM Plex Mono",ui-monospace,"SFMono-Regular",Menlo,monospace;
  --accent:var(--ink);            /* optional; off by default */
  color-scheme:light;
}
html[data-accent="cobalt"]{ --accent:#0047ab }
html[data-accent="brick"] { --accent:#a63a28 }
html[data-accent="forest"]{ --accent:#0b6a3c }

*,*:before,*:after{ box-sizing:border-box }
body{ margin:0; background:var(--bg); color:var(--ink);
      font:13px/1.5 var(--sans);
      padding-left:max(16px,env(safe-area-inset-left,0px));
      padding-right:max(16px,env(safe-area-inset-right,0px));
      padding-block:28px 40px }
.wrap{ max-width:1200px; margin:0 auto }
.num{ font-family:var(--mono); font-variant-numeric:tabular-nums }
h1,h2,h3{ text-wrap:balance }
p,li,dd,summary,blockquote{ text-wrap:pretty }
```
