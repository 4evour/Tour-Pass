<div align="center">

# 🧭 Tour Pass

**一份提示词，一本好看的旅行手册。**

![version](https://img.shields.io/badge/version-v0.3-1d4a3d)
![output](https://img.shields.io/badge/output-single%20HTML-bb4a2e)
![deploy](https://img.shields.io/badge/deploy-none-8a7f6a)

[![Tour Pass 泉州三日示例封面](./examples/screenshots/quanzhou-cover.png)](./examples/quanzhou-3day.html)

[打开示例](./examples/quanzhou-3day.html) · [A4 PDF](./examples/quanzhou-3day.pdf) · [桌面截图](./examples/screenshots/quanzhou-desktop.png) · [手机截图](./examples/screenshots/quanzhou-mobile.png)

</div>

## 怎么用

```text
tourpass.md  +  一句旅行想法   →   任意 AI   →   城市+天数.html
```

1. 把 [`tourpass.md`](./tourpass.md) 发给 AI（豆包、DeepSeek、ChatGPT、Gemini 都可以）。
2. 说清目的地和天数，比如「泉州三日，两个人，喜欢古城和寺庙，慢一点」。
3. 保存返回的 `.html`，双击打开；`Ctrl+P` 可打印成 A4。

> **Codex / Claude Code**：把 [`SKILL.md`](./skill/tour-pass-itinerary/SKILL.md) 放进 skills 目录，直接说需求即可。

## 手册里有什么

| 模块 | 得到什么 |
|:---|:---|
| 🖼 **封面** | 深绿底 + 大标题；有图时全幅实景，渐变过渡到文字区 |
| 🕰 **时间轴** | 每站的时间、停留与交通；附「地址 / 开放 / 门票 / 预约」和高德地图入口 |
| 📌 **折叠与备选方案** | 点每日标题即可收起；每天末尾列出下雨、太累、闭馆排队时怎么改 |
| 📷 **照片** | 联网 AI 自己找图：封面大图、每日主图、美食小图；找不到就不放，失败自动隐藏 |
| 🖨 **打印** | 手机 / 桌面自适应，A4 排版；打印前自动展开折叠区 |

## 仓库

| 路径 | 用途 |
|---|---|
| [`tourpass.md`](./tourpass.md) | 主文件：规则 + HTML 模板 + 占位符 + 完整的 DAY 示例 |
| [`skill/tour-pass-itinerary/SKILL.md`](./skill/tour-pass-itinerary/SKILL.md) | 同内容的 skill 版本，供 Codex / Claude Code 使用 |
| [`examples/`](./examples) | 泉州三日示例：[HTML](./examples/quanzhou-3day.html) · [PDF](./examples/quanzhou-3day.pdf) · [说明](./examples/README.md) · [截图](./examples/screenshots) |

`tourpass.md` 与 `SKILL.md` 内容相同，改一份要同步另一份。

## 设计

| 约束 | 规则 |
|---|---|
| **版式冻结** | AI 只填占位符和 DAY；`<style>` / `<script>` 原样保留 |
| **内容具体** | 没把握的开放、票价、预约写「出发前查」，不编造 |
| **图片宁缺毋滥** | 只放联网核实过的真实照片；缺图不留空框 |
| **单文件交付** | 只交付一个 `.html`，不贴进聊天，不降级成纯文本 |

> ✅ **v0.3 试跑**：4 个隔离工作区（泉州 ×2 / 成都四日 / 西安三日）+ Gemini 网页版泉州一份；5 份产出的 `<style>` / `<script>` 与模板逐字节一致。示例 390 / 1280 无横向溢出，A4 为 9 页。

<sub>**边界**：开放时间、票价、预约以官方为准 · 图片是外链，失效自动隐藏 · 不提供实时预订或比价</sub>

---

<sub>旧版行程规划器（Python / FastAPI / 多 Agent）已归档 → [tag](https://github.com/4evour/Tour-Pass/tree/legacy-planner-before-prompt-pivot-20261216) · [archive 分支](https://github.com/4evour/Tour-Pass/tree/archive/legacy-planner-20261216)</sub>
