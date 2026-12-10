# 灰度.skill · huidu-skill

> 把 Agent 变成一名研究报告设计师——纯黑白、灰度数据编码、高密度排版。

![reference](assets/reference-og.png)

## 这是什么

`huidu-skill` 是一个符合 [agentskills.io](https://agentskills.io) 开放规范的 AI Agent 技能包。
安装后，你的 Agent 将具备 **"纯黑白研究文档"** 风格的完整网页设计能力——
从 benchmark 榜单到灰度热力图、从条形图表格到折叠式方法论，输出像**学术论文 / 年报 / 终端读数**一样严肃可信的 HTML。

视觉参考：[agentmoneybench.com](https://agentmoneybench.com/)（仅作 reference，不绑品牌）。

---

## 核心信条（The Seven Iron Rules）

这个风格的精髓是：**每一种视觉资源都花在传达信息上，没有一处装饰是浪费的。**

| # | 铁律 | 手法 |
|---|---|---|
| 1 | 零彩色 | 只有黑、白、灰阶；默认不做深色模式 |
| 2 | 灰度编码数据 | `rgba(0,0,0, 0.12 + 比值×0.78)`，>0.55 自动反白 |
| 3 | 密度即可信度 | 13px / 1.5 行高 / 1200px 宽 / `ch` 单位限宽 |
| 4 | 负字距 | 字号越大字距越紧：`.01em → .015em → .025em` |
| 5 | 共享边框 | 一个外框 + 内部单边线，永不出现双线 |
| 6 | 等宽只给数字 | IBM Plex Mono + `tabular-nums`，数字不是文字是数据 |
| 7 | 功能性动效 | 只在排序 / 展开 / 切换时动，160-240ms |

---

## 它能做什么

| # | 能力 | 产出 |
|---|---|---|
| 1 | **Benchmark 评测页** | 分组表头 + 可排序榜单 + 8px 三角箭头 + tabular-nums |
| 2 | **灰度热力图** | 黑色透明度编码强度，超阈值自动反白，零彩色 |
| 3 | **条形图表格** | 实心底条 + 半透明对比条 + 参考线标记，三层数据零色彩 |
| 4 | **研究报告首页** | 38px 负字距大标题 + 双栏 intro + 黑框 facts 定义列表 |
| 5 | **高亮发现区** | 共享边框的三格卡片，像一张连续的表 |
| 6 | **折叠方法论 / FAQ** | 原生 `<details>` + 单个 `+`/`−` 指示器 |
| 7 | **可选强调色开关** | 默认关闭；开启后只允许一个元素用色，绝不污染数据 |
| 8 | **中英文站点** | 中文重建规则：14px 起步、行高 1.7、`ch` 换算、负字距收敛 |

---

## 何时触发

> 灰度风格、灰度.skill、huidu、黑白研报、纯黑白网站、数据密集报告、benchmark 页面、评测榜单、leaderboard、热力图、研究报告网页、白皮书网页、技术审计页、实验记录、数据文档、monochrome report、grayscale heatmap、pure black and white、research document style、agentmoneybench、Plex Sans、tabular nums、density typography、negative letter spacing、shared border grid……

---

## 该学什么审美

这个站好看的真正原因不是"简约"，而是：

- **颜色不用来好看，用来编码强度** —— 灰度热力图，没有红绿情绪暗示
- **密度不用来炫技，用来传达可信度** —— 13px 像论文，一眼就知道是认真的东西
- **字距不用来"设计感"，用来表达层级** —— 越大越紧，像铅字印刷
- **边框不用来分隔盒子，用来构成一张连续的表** —— 共享边框，永不双线
- **动效不用来吸引眼球，用来反馈状态变化** —— 静止时绝不乱动

一句话：**它不讨好你，它尊重你的时间。** 这正是投研报告最该有的气质。

---

## 与工坊其他 skill 的区别

**不要混用**——同一个项目里只选一个：

| Skill | 风格 | 用它做 |
|---|---|---|
| `huidu-skill`（本） | 纯黑白 + 灰度数据编码 + 共享边框 | Benchmark、研报、数据文档 |
| `blueprint-skill` 蓝图 | 直角网格 + 单一强调色 | 开发者工具、SaaS、产品矩阵 |
| `gazette-skill` 公报 | 衬线报纸 + 报头 + 金融数据密度 | 金融编辑、排行榜、研究报告叙事 |
| `helvet-skill` 瑞士风 | Swiss Style 杂志信息图 | 信息图、海报 |
| `panda-skill` 熊猫 | 双色 SaaS 反色 | 强对比营销页 |
| `nocturne-skill` 深空 | 暗色终端 + 琥珀金 | 深色优先科技站 |

**与 blueprint 的关键区别**：blueprint 是**产品页**的简洁（卖东西），huidu 是**研究文档**的简洁（证明事情）。

---

## 快速上手

```bash
mkdir -p ~/.workbuddy/skills/
git clone https://github.com/D-kart/huidu-skill.git ~/.workbuddy/skills/huidu-skill
```

重启客户端后说：

- 「用灰度风格给我做个 benchmark 榜单」
- 「用 huidu.skill 把这份数据报告写成网页」
- 「做个黑白研报页，要热力图和可排序表格」

---

## 目录结构

```
huidu-skill/
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── LICENSE                       # MIT © 2026 OPC-Studio
├── .gitignore
├── references/
│   ├── design-system.md          # 色板、字号、ch 限宽、两级线、灰度公式、断点
│   ├── components.md             # 8 个可复制组件配方
│   └── localization-zh.md        # 中文重建规则
└── assets/
    ├── starter-template.html     # 单文件完整报告，含可选强调色开关
    └── reference-og.png          # 参考站 OG 图
```

---

## 设计令牌速查

```css
:root{
  --bg:#ffffff; --ink:#000000; --muted:#6b6b6b;
  --rule:#e4e4e4; --tile:#f5f5f5;
  --sans:"IBM Plex Sans",sans-serif;
  --mono:"IBM Plex Mono",monospace;
  color-scheme:light;              /* no dark theme */
}
body{ font:13px/1.5 var(--sans) }
.num{ font-variant-numeric:tabular-nums }
/* heatmap */
background: rgba(0,0,0, 0.12 + ratio*0.78);
if(ratio>0.55) color: var(--bg);
```

---

## 中文站必读

`references/localization-zh.md` 包含完整规则。三个最关键点：

1. **13px 中文太小** → 正文 14px，行高 ≥1.7
2. **负字距对汉字是灾难** → 中文标题最多 `-.01em`，靠字重补偿
3. **`ch` 换算** → 1 汉字 ≈ 2ch，68ch ≈ 34 汉字，仍是舒适行长

---

## 自检清单

- [ ] CSS 里除了中性色阶，没有其它颜色（强调色未启用时）
- [ ] 没有深色主题变量
- [ ] 热力图用 `0.12 + ratio×0.78`，>0.55 反白
- [ ] 正文 13px / 1.5，`max-width` 用 `ch`
- [ ] 大标题负字距随字号增大
- [ ] 卡片组共享外框，无双线
- [ ] 等宽字体只用于数字，`tabular-nums` 已启用
- [ ] 线宽只有 2px（结构）和 1px（内部）
- [ ] 动效只有 160-240ms 的功能性过渡
- [ ] `text-wrap:balance` / `pretty` 已应用

---

## License

MIT © 2026 OPC-Studio

视觉参考：agentmoneybench.com（仅作 reference，不绑品牌）。
