# 中文重建规则 (Chinese Rebuild Rules)

**必读**：做中文站点前必须读。英文原版的四个假设在中文下全部失效——字体、字号、`ch` 单位、负字距。

---

## 一、四个失效点

| 英文原设计 | 中文下的问题 | 处理方案 |
|---|---|---|
| IBM Plex Sans / Mono | 无中文字形，中文会掉到系统默认字体，字形风格断裂 | 字体栈英文在前、中文在后，中文指定思源黑体/苹方/微软雅黑 |
| 13px / 1.5 行高 | 汉字笔画密，13px 糊成一团，1.5 行高挤成一片 | 中文正文 14px 起步，行高 1.7-1.75 |
| `max-width:68ch` | `ch` 是数字 `0` 的宽度，汉字约等于 2ch → 68ch 只有 34 个汉字，偏窄但可用 | 保持 68-84ch，或直接用 `34em`-`42em` 更直观 |
| 负字距 `-.025em` | 汉字是方块字，负字距会让字互相挤压，不像印刷更像错误 | 中文标题最多 `-.01em`，或取消负字距靠字重补偿 |

---

## 二、字体栈

```css
--sans: "IBM Plex Sans", "Noto Sans SC", "Source Han Sans SC",
        "PingFang SC", "HarmonyOS Sans SC", "Microsoft YaHei", sans-serif;
--mono: "IBM Plex Mono", ui-monospace, "SFMono-Regular", Menlo,
        "Noto Sans Mono CJK SC", "PingFang SC", monospace;
```

**英文在前，中文在后**：数字和英文术语由 Plex 接管，中文自动落到思源黑体。顺序反了，数字会变成中文字体的数字，表格立刻散架。

### 等宽字体的中文陷阱

命令、哈希、交易 ID 保持纯英文——一旦混入中文，中文部分会掉到 PingFang，行高和字宽都变，表格列对不齐。中文说明放到命令框外面。

```html
<!-- 正确 -->
<p class="s1">以下为链上交易标识</p>
<code class="num">0x7a3f...c91e</code>

<!-- 错误 -->
<code class="num">交易标识 0x7a3f...c91e</code>
```

---

## 三、中文字号阶梯

| 层级 | 英文 | 中文 | 中文行高 | 字重 | 字距 |
|---|---|---|---|---|---|
| 大标题 | 38px | **36-40px** | 1.3 | 700 | `-.01em` 或 0 |
| H1 | 22px | **22px** | 1.4 | 700 | `-.01em` 或 0 |
| 关键发现 | 20px | **20px** | 1.5 | 600 | `-.01em` |
| 引导段 | 16px | **16px** | 1.7 | 400 | 0 |
| 区块标题 | 15px | **15px** | 1.5 | 600 | 0 |
| 正文小标 | 14px | **14px** | 1.6 | 600 | 0 |
| 正文 | 13px | **14px** | **1.75** | 400 | 0 |
| 表格数字 | 12.5px | **12.5px** | 1.5 | 400 | 0 |
| 元数据 | 12px | **12px** | 1.6 | 400 | `0.04em` |
| 表头 | 11.5px | **12px** | 1.5 | 500 | `0.02em` |

```css
html[lang="zh"] body{ font-size:14px; line-height:1.75 }
html[lang="zh"] .lede.headline{ letter-spacing:-.01em; line-height:1.3 }
html[lang="zh"] h1{ letter-spacing:-.01em; line-height:1.4 }
```

### 负字距的处理原则

英文的无衬线大标题靠负字距获得"印刷感"；中文靠**字重 + 行高 + 留白**获得同样的品质：

- 中文大标题用字重 700，字号 36-40px
- 字距设为 `-.01em` 或干脆 0，**绝不要 `-.025em`**
- 标题下方留 16-20px 空白，比字距更能制造呼吸感

如果中英混排（标题里有英文品牌名），只对英文部分应用负字距：

```html
<h2 class="lede headline">Agent <span class="zh">金钱基准</span></h2>
```
```css
.lede.headline{ letter-spacing:-.025em }
.lede.headline .zh{ letter-spacing:0 }
```

---

## 四、`ch` 单位的中文换算

`ch` = 数字 `0` 的宽度。汉字宽度约等于 `2ch`。

| 英文原值 | 中文等价汉字数 | 中文建议 |
|---|---|---|
| 22ch | 约 11 字 | 中文大标题一行 11-14 字 |
| 60ch | 约 30 字 | 引导段 |
| 68ch | 约 34 字 | 正文标准 |
| 72ch | 约 36 字 | 问答正文 |
| 90ch | 约 45 字 | 说明文字 |
| 120ch | 约 60 字 | 脚注 |

14px 中文正文下，**34-42 字/行**是舒适区间。所以 68ch / 84ch 都能用，超过 100ch 一行就太长。

也可以直接用 `em`，对中文更直观：

```css
html[lang="zh"] p{ max-width:38em }   /* 约 38 个汉字 */
```

---

## 五、排版细节的中文适配

**`text-wrap`**：`balance` 在 Chrome 对中文标题有效，保留；`pretty` 对中文效果有限，保留无妨（不会出错）。

```css
h1,h2,h3{ text-wrap:balance }
p,li,dd,summary{ text-wrap:pretty }
```

**`white-space: nowrap`**：中文里不要对长短语用 nowrap，容易撑破容器。只对数字、ID、金额使用。

**kicker / eyebrow**：英文靠小写 + 灰字；中文没有大小写，改用字距：

```css
.kicker{ font-size:12px; color:var(--muted); letter-spacing:.08em }
```

**`tabular-nums`**：对阿拉伯数字仍然有效，中文数字（一二三）不适用。报告里一律用阿拉伯数字。

**标点**：用全角标点（，。；：""）。数字与中文之间加一个窄空格。

---

## 六、字体加载方案（三档）

### 档 1：系统字体栈（默认，最快）

```css
--sans: -apple-system, "PingFang SC", "HarmonyOS Sans SC",
        "Microsoft YaHei", "Source Han Sans SC", sans-serif;
--mono: ui-monospace, "SFMono-Regular", Menlo, Consolas, monospace;
```

中文零请求、零闪烁。数字仍由系统等宽字体接管，表格对齐没问题。

### 档 2：Google Fonts（海外访问）

```html
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500&family=Noto+Sans+SC:wght@400;500;600;700&display=swap" rel="stylesheet">
```

Noto Sans SC 体积大，务必 `display=swap`，只引用到的字重。国内网络不稳定，国内项目不要用。

### 档 3：国内 CDN（中文网字计划）

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/cn-fontsource-noto-sans-sc-webfont@latest/font.css">
```

分片加载，国内可访问。适合需要统一字形的研究报告。

---

## 七、灰度热力图的中文适配

热力图本身不需要改——数字和灰度是通用语言。但表头的中文列标题要注意：

```css
.heat th{ font-size:12px; line-height:1.4; white-space:normal; vertical-align:bottom }
```

中文表头允许换行（不像英文 `white-space:nowrap`），否则长列名会撑破表格。

---

## 八、中文站点自检清单

- [ ] 字体栈英文在前、中文在后
- [ ] 正文字号 14px、行高 ≥ 1.7
- [ ] 大标题字距是 `-.01em` 或 0，不是 `-.025em`
- [ ] 正文 `max-width` 用 68-84ch 或 34-42em
- [ ] 命令框、交易 ID 内无中文
- [ ] 中文表头允许换行
- [ ] 使用全角标点，数字保留阿拉伯数字
- [ ] 全站无彩色（或强调色仅一处）
- [ ] 无深色主题
