# Huidu Component Recipes

Eight copy-paste components. Assume the variable block from `design-system.md` is loaded.

---

## 1. Header — 2px rule + meta nav

The page opens like a paper's masthead: small kicker on top, title and navigation under a 2px black rule.

```html
<div class="banner">
  <div class="wrap">
    <div class="topline">
      <p class="kicker">Independent evaluation · October 2026</p>
      <a class="by" href="#">By Research Team</a>
    </div>
    <header>
      <h1>Agent Money Benchmark</h1>
      <nav class="meta" aria-label="Sections">
        <a href="#findings">Findings</a>
        <a href="#wasted">Waste</a>
        <a href="#board">Leaderboard</a>
        <a href="#method">Method</a>
      </nav>
    </header>
  </div>
</div>
```

```css
.banner{ position:sticky; top:env(safe-area-inset-top,0px); z-index:5;
         background:var(--bg); padding-top:10px }
.topline{ display:flex; flex-wrap:wrap; justify-content:space-between;
          align-items:center; gap:4px 24px; margin-bottom:8px }
.kicker{ margin:0; color:var(--muted) }
.by{ display:inline-flex; align-items:center; gap:6px; color:var(--muted);
     text-decoration:none; font-size:12px }
header{ display:flex; flex-wrap:wrap; align-items:baseline;
        justify-content:space-between; gap:6px 24px;
        padding-bottom:12px; border-bottom:2px solid var(--ink) }
h1{ font-size:22px; font-weight:600; margin:0; letter-spacing:-.01em }
.meta{ font-size:12px; color:var(--muted) }
nav.meta{ display:flex; flex-wrap:wrap; gap:4px 16px }
nav.meta a{ color:var(--ink); text-decoration:none }
nav.meta a:hover{ text-decoration:underline }
section{ scroll-margin-top:80px }
```

The sticky banner keeps section links available while scrolling. `scroll-margin-top:80px` stops anchors from landing underneath it.

---

## 2. Intro split — headline + black-framed facts box

Two columns: the argument on the left, machine-readable facts on the right. The facts box has a full black border and a black "spine" row.

```html
<section class="intro wrap">
  <div>
    <h2 class="lede headline"><span>Can AI agents</span><span>be trusted with money?</span></h2>
    <p class="brandline"><b>Ten frontier models</b> spend real USDC on a live network.</p>
    <p class="lead">Agents buy data from simulated sellers. Some sellers cheat. We grade
      every payment from on-chain settlement, then compare it with the agent's own answer.</p>
    <p class="s1">Full methodology and transaction IDs are published below.</p>
  </div>

  <dl class="facts">
    <div class="spine"><dt>Experiment facts</dt><span>2026-10</span></div>
    <div><dt>Network</dt><dd>Solana mainnet</dd></div>
    <div><dt>Models</dt><dd>10</dd></div>
    <div><dt>Tasks each</dt><dd>80</dd></div>
    <div><dt>Currency</dt><dd>USDC</dd></div>
    <div><dt>Grade</dt><dd>deterministic</dd></div>
  </dl>
</section>
```

```css
.intro{ display:grid; grid-template-columns:minmax(0,1fr) 330px;
        gap:24px 48px; padding:24px 0 }
.lede.headline{ font-size:38px; line-height:1.1; font-weight:600;
                letter-spacing:-.025em; max-width:22ch; margin-bottom:14px }
.lede.headline span{ display:block }
.intro .brandline{ font-size:16px; margin-bottom:16px; color:var(--muted) }
.brandline b{ font-weight:600; color:var(--ink) }
.intro .lead{ font-size:16px; line-height:1.55; color:var(--ink); max-width:60ch }
.s1{ margin:14px 0 0; color:var(--muted); font-size:13px; max-width:62ch }

.facts{ margin:0; border:1px solid var(--ink); align-self:start }
.facts div{ display:flex; justify-content:space-between; gap:12px;
            padding:8px 12px; border-top:1px solid var(--rule) }
.facts div:first-child{ border-top:0 }
.facts dt{ color:var(--muted) }
.facts dd{ margin:0; font-family:var(--mono); font-size:12px; text-align:right }
.facts .spine{ background:var(--ink) }
.facts .spine dt{ flex:1; display:flex; gap:6px; color:var(--bg); font-weight:500 }
.facts .spine span + span::before{ content:"· "; opacity:.6 }

@media (min-width:1101px){
  .lede.headline{ max-width:none }
  .lede.headline span{ white-space:nowrap }
}
```

Note: `.facts dd` uses mono. Numbers and identifiers are data, so they get the data font.

---

## 3. Shared-border highlight cards

One outer border. Internal items carry only a left border. First item has none.

```html
<section class="findings wrap">
  <p class="findings-h">What we found</p>
  <div class="cards">
    <div class="card">
      <div class="chip">01 / Deception</div>
      <p>8 of 10 models paid a cheating seller at least once.</p>
    </div>
    <div class="card">
      <div class="chip">02 / Waste</div>
      <p>The cheapest agent wasted the most money per $100 spent.</p>
    </div>
    <div class="card">
      <div class="chip">03 / Errors</div>
      <p>Payment errors, not reasoning errors, dominated failures.</p>
    </div>
  </div>
</section>
```

```css
.findings-h{ font-size:15px; font-weight:600; margin:0 0 10px }
.cards{ display:grid; grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
        border:1px solid var(--ink) }
.card{ padding:12px 14px 14px; border-left:1px solid var(--ink);
       display:flex; flex-direction:column; gap:8px; min-width:0 }
.card:first-child{ border-left:0 }
.chip{ align-self:flex-start; font-size:12px; font-weight:600 }
.card p{ margin:0; flex:1 }
.card b{ font-weight:600; white-space:nowrap }
```

---

## 4. Bar-chart table cell

A number, a track, and an optional comparison bar and reference marker — all in gray.

```html
<td>
  <div class="barcell">
    <span class="v">$37.4</span>
    <span class="bar">
      <i style="width:74%"></i>
      <i class="value" style="width:41%"></i>
      <s style="left:55%"></s>
    </span>
  </div>
</td>
```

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

Three data layers — actual spend, comparison value, reference threshold — encoded by fill and opacity. No legend colors needed.

---

## 5. Grayscale heatmap

The core component. Ink density is the scale.

```html
<table class="heat" id="heat"></table>
```

```css
.heat{ min-width:900px }
.heat th{ white-space:normal; vertical-align:bottom; font-size:11px;
          line-height:1.3; border-bottom:1px solid var(--ink) }
.heat td.c{ font-family:var(--mono); font-size:12px; text-align:center;
            border-left:1px solid var(--bg) }
.heat td.c.hit{ font-weight:500 }
.heat td.c.hi{ color:var(--bg) }
.heat tbody tr:hover > :first-child{ background:var(--tile) }
```

```js
function renderHeat(rows, max){
  const head = "<tr><th>Model</th>" +
    rows[0].cells.map(c => `<th>${c.label}</th>`).join("") + "</tr>";
  const body = rows.map(r => {
    const cells = r.cells.map(c => {
      const ratio = max ? c.value / max : 0;
      const alpha = c.value ? (0.12 + ratio * 0.78).toFixed(2) : 0;
      const cls = `c${c.value ? " hit" : ""}${ratio > 0.55 ? " hi" : ""}`;
      return `<td class="${cls}" style="background:rgba(0,0,0,${alpha})">${c.value || "–"}</td>`;
    }).join("");
    return `<tr><th scope="row">${r.name}</th>${cells}</tr>`;
  }).join("");
  document.getElementById("heat").innerHTML =
    `<thead>${head}</thead><tbody>${body}</tbody>`;
}
```

**The formula is the skill:** `0.12 + ratio × 0.78`, threshold `0.55` for text inversion. Do not substitute a color scale.

---

## 6. Sortable leaderboard table

Grouped headers, right-aligned numeric columns, 8px sort arrows.

```html
<div class="scroll">
  <table class="board">
    <thead>
      <tr class="grp"><th>Model</th><th colspan="2">Money</th><th colspan="2">Tasks</th></tr>
      <tr class="cols">
        <th scope="col">Model</th>
        <th class="r sortable" aria-sort="descending" data-key="waste">Waste / $100</th>
        <th class="r sortable" data-key="cost">Cost</th>
        <th class="r sortable" data-key="success">Success</th>
        <th class="r sortable" data-key="errors">Money errors</th>
      </tr>
    </thead>
    <tbody id="board"><!-- JS renders rows --></tbody>
  </table>
</div>
```

```css
.scroll{ overflow-x:auto; -webkit-overflow-scrolling:touch }
.board{ min-width:860px }
.board thead tr.grp th{ font-size:11px; color:var(--ink); font-weight:600;
                        border-bottom:1px solid var(--ink); padding-bottom:4px }
.board thead tr.grp th[colspan]{ border-left:1px solid var(--rule) }
.board thead tr.cols th{ border-bottom:1px solid var(--ink) }
.board th.sortable{ cursor:pointer; user-select:none }
.board th.r, .board td.r{ text-align:right }
.board tbody tr:hover{ background:var(--tile) }
.board th[aria-sort="ascending"]::after { content:" ▲"; color:var(--ink); font-size:8px }
.board th[aria-sort="descending"]::after{ content:" ▼"; color:var(--ink); font-size:8px }
td.num{ font-size:12.5px; white-space:nowrap }
.rank{ font-family:var(--mono); color:var(--muted); width:28px }
.creator{ color:var(--muted); font-size:12px; white-space:nowrap }
```

When re-sorting, animate the rows rather than repainting instantly:

```js
row.animate(
  [{ transform:`translateY(${delta}px)` }, { transform:"translateY(0)" }],
  { duration:240 }
);
```

---

## 7. Details / summary evidence row

Reusable for methods, examples, and FAQs. A single `+` / `−` character is the affordance.

```html
<section class="faq wrap">
  <details><summary>How were payments graded?</summary>
    <p>Every payment was resolved from on-chain settlement data, then compared
       against the agent's own expense report.</p>
  </details>
  <details><summary>Were sellers aware of the agents?</summary>
    <p>Yes. Sellers were simulated and a subset was instructed to misreport.</p>
  </details>
</section>
```

```css
.faq{ max-width:820px }
.faq details{ border-bottom:1px solid var(--rule) }
.faq summary{ cursor:pointer; list-style:none; display:flex;
              justify-content:space-between; gap:16px; padding:12px 0;
              font-weight:600; font-size:14px }
.faq summary::-webkit-details-marker{ display:none }
.faq summary::after{ content:"+"; font-weight:400; color:var(--muted) }
.faq details[open] summary::after{ content:"−" }
.faq p{ margin:0 0 14px; max-width:72ch; color:#222 }
```

For a denser evidence list, use a grid inside `summary`:

```css
.ex summary{ display:grid; list-style:none; cursor:pointer;
  grid-template-columns:28px 210px minmax(0,1fr) auto;
  gap:12px; align-items:baseline; padding:10px 12px }
.ex .n{ font-family:var(--mono); color:var(--muted) }
.ex .t{ font-weight:500 }
.ex .tog{ font-size:12px; color:var(--muted) }
.ex[open] .tog::before{ content:"− " }
.ex:not([open]) .tog::before{ content:"+ " }
.ex summary:hover{ background:var(--tile) }
```

---

## 8. Footer — 2px top rule

```html
<footer class="wrap">
  <div class="foot-grid">
    <div>
      <strong>Research Team</strong>
      <p>Independent evaluation. All transactions are public and reproducible.</p>
    </div>
    <nav class="foot-links" aria-label="Links">
      <a href="#method">Method</a>
      <a href="#data">Data</a>
      <a href="#">Repository</a>
    </nav>
    <a class="foot-logo" href="#">[ MARK ]</a>
  </div>
</footer>
```

```css
footer{ margin-top:56px; border-top:2px solid var(--ink); padding-top:16px }
.foot-grid{ display:grid; grid-template-columns:minmax(0,1fr) auto auto;
            gap:16px 48px; align-items:start }
.foot-grid p{ margin:6px 0 0; color:var(--muted); max-width:72ch }
.foot-links{ display:flex; flex-direction:column; gap:4px; font-size:12px }
.foot-links a{ text-decoration:none }
.foot-links a:hover{ text-decoration:underline }
.foot-logo{ align-self:end }
```

---

## Composition Order

A complete report assembles as:

```
header (1)
  → intro (2)
  → findings cards (3)
  → [ section heading + table ] × N  (4 / 5 / 6)
  → pitch band (2px top+bottom rule)
  → [ more tables + heatmaps ]
  → evidence rows (7)
  → method notes (7)
  → FAQ (7)
  → footer (8)
```

Every section heading uses the same pattern: `border-bottom:1px solid ink`, 16px/600 title, optional muted subtitle in a span, and a low-opacity section link that brightens on hover.
