<div align="center">

# 🧭 Tour Pass

**把 AI 的旅行攻略，变成一本能打开、能打印的手册。**

不用装 App · 不用部署 · 不用 API Key<br>
一份排版提示词 + 一句旅行想法，换一册有封面、时间轴、地图、照片和 Plan B 的 HTML 小册子。

![version](https://img.shields.io/badge/version-v0.6-1d4a3d)
![output](https://img.shields.io/badge/output-single%20HTML-bb4a2e)
![deploy](https://img.shields.io/badge/deploy-none-8a7f6a)

**⬇ [下载 tourpass.md](https://github.com/4evour/Tour-Pass/releases/latest/download/tourpass.md)**　·　[看泉州示例](./examples/quanzhou-3day.html)　·　[Releases](https://github.com/4evour/Tour-Pass/releases)

**v0.6 新**：默认今天出发 · 开放时间先查全 · 小图放宽但封面/主图不降质

</div>

## 别再把攻略留在聊天记录里

问 AI「泉州三日怎么玩」，你会得到一段很长的回答。Tour Pass 把这些内容变成一件**能带出门的成品**：

- **像一本小杂志** — 封面、每天一个主题标题、时间轴、真实照片，不是一大段 Markdown。
- **能照着走** — 每站几点到、逛多久、怎么走；地址、开放、门票、预约和高德入口都在手边。
- **有备选方案** — 每天 4 条 Plan B：下雨、太累、闭馆或排队、带家人走不动，都提前想好。
- **随手能看** — 手机 / 电脑自适应，`Ctrl+P` 变成 A4；单文件，下载、转发、打印都方便。
- **时间不糊弄** — 主要景点的开放时段、最后入场、闭馆日尽量先查全；查到写具体时间，查不到才写「出发前查」。

适合：周末短途 · 带父母旅行 · 朋友结伴 · 一个人慢慢逛 · 把收藏夹里的行程整理成册。

## 成品预览

[![Tour Pass 泉州三日示例封面](./examples/screenshots/quanzhou-cover.png)](./examples/quanzhou-3day.html)

[打开 HTML](./examples/quanzhou-3day.html) · [A4 PDF](./examples/quanzhou-3day.pdf) · [桌面截图](./examples/screenshots/quanzhou-desktop.png) · [手机截图](./examples/screenshots/quanzhou-mobile.png)

> 示例是实际生成的 v0.4 样张（版式与 v0.6 相同，未手工补图）；v0.6 的实测见下方「已验证」。

## 30 秒上手

**① 下载提示词**：点上面的「下载 tourpass.md」；不能传文件的话，[打开文件](./tourpass.md)后全选复制也可以。

**② 发给 AI**：把 `tourpass.md` 和下面这句话一起发给豆包、DeepSeek、ChatGPT 或 Gemini：

> 请严格按照这份 Tour Pass 提示词，为我做一份旅行手册：泉州三日，两个人，朋友出行，喜欢古城和寺庙，节奏慢一点。请直接给我可下载的 `.html` 文件。

**③ 打开结果**：保存 AI 返回的 `.html`，双击用浏览器打开；`Ctrl+P` 即可打印成 A4。换目的地，只要改第 ② 步里那句话。

> 已经有行程或订单？把它们一起贴给 AI，说「按这个模板排成手册」。想改一版？把 HTML 和修改意见一起发回给 AI，保留模板、只改内容。

> 没给具体日期时，默认**从今天起排**，并按出发日当地当季写穿着与提醒；想指定日期直接说即可。

> Codex / Claude Code：把 [`SKILL.md`](./skill/tour-pass-itinerary/SKILL.md) 放进 skills 目录，直接说需求。

## 手册里有什么

| 模块 | 得到什么 |
|:---|:---|
| 🖼 **封面** | 深绿底 + 大标题；有图时全幅实景，渐变过渡到文字区 |
| 🕰 **时间轴** | 每站的时间、停留与交通；附「地址 / 开放 / 门票 / 预约」和高德地图入口，尽量写具体开放时段与闭馆日 |
| 🗓 **日期与当季** | 没给日期时默认从今天起排；按出发日当地当季写穿着、饮品与户外提醒 |
| 🗂 **按天查看** | 顶部自动生成「全部 / DAY 01…」按钮；点一天只看当天，回到「全部」恢复；打印仍输出全部 |
| 📌 **折叠与备选方案** | 点每日标题即可收起；每天末尾 4 条，覆盖下雨、太累、闭馆排队和另一个真实场景 |
| 📷 **照片** | 联网 AI 自己找图：封面大图、每日主图、每天 2–4 张景点/美食小图；3 天 8–12 张、5 天 14–20 张；来源可追溯，找不到就不放 |
| 🖨 **打印** | 手机 / 桌面自适应，A4 排版；打印前自动展开折叠区并恢复全部天 |

## 为什么每次都像同一位设计师排的？

内容可以千变万化，版式不能。Tour Pass 把最容易失控的 `<style>`、布局和脚本锁住，AI 只负责内容与选图：

| 约束 | 规则 |
|---|---|
| **版式冻结** | AI 只填占位符和 DAY；`<style>` / `<script>` 原样保留 |
| **内容具体** | 没把握的开放、票价、预约写「出发前查」，不编造 |
| **开放时间** | 先查全：时段、最后入场、闭馆日、季节时制；查到写具体并标「以现场为准」，查不到才写「出发前查」 |
| **图片宁缺毋滥** | 来源可追溯（Wikimedia / 官方文旅 / 政府 / 官方媒体）；封面/主图 ≥800×500 横向，小图 ≥600px；不逐张下载审图；缺图不留空框 |
| **过程不设限** | 不限制步数 / 工具次数或模型思考强度；不跑浏览器验证、不写验证脚本；429 或超时一次就跳过 |
| **单文件交付** | 只交付一个 `.html`，不贴进聊天，不降级成纯文本 |

它不是订票或比价工具，也不承诺实时营业信息；它做的是把查到的好内容，排成一本拿得出手的手册。

## 仓库

| 路径 | 用途 |
|---|---|
| [`tourpass.md`](./tourpass.md) | 主文件：规则 + HTML 模板 + 占位符 + 完整的 DAY 示例 |
| [`skill/tour-pass-itinerary/SKILL.md`](./skill/tour-pass-itinerary/SKILL.md) | 同内容的 skill 版本，供 Codex / Claude Code 使用 |
| [`examples/`](./examples) | 泉州三日示例：[HTML](./examples/quanzhou-3day.html) · [PDF](./examples/quanzhou-3day.pdf) · [说明](./examples/README.md) · [截图](./examples/screenshots) |
| [`DEVELOPMENT.md`](./DEVELOPMENT.md) | 维护者内部：需求去向、验收口径与版本方向（**不要和 `tourpass.md` 一起上传**） |

`tourpass.md` 与 `SKILL.md` 内容相同，改一份要同步另一份。

<details>
<summary>已验证、边界与旧版归档</summary>

**已验证**：v0.6 收紧规则后，在两个全新隔离工作区复测 —— **3 天**：12.1 分钟 / 20 站 / 12 张图（全部加载）/ 4,224 汉字 / 开放具体 7/9；**5 天**：9.7 分钟 / 36 站 / 20 张图（全部加载）/ 6,173 汉字 / 开放具体 11/16。两组都从 **2026-12-17** 起排、按冬季写，日期/季节与临时闭馆信息入稿；`<style>` / `<script>` 与模板逐字节一致，390 / 1280 无横向溢出，按天查看与完整打印通过。规则 8 自检会核对封面/主图横向且 ≥800×500、小图 ≥600px 宽。示例 A4 为 9 页；v0.3 的 4 个隔离工作区（泉州 ×2 / 成都四日 / 西安三日）加 1 份 Gemini 网页版产出对照亦留档。

**边界**：开放时间、票价、预约以官方为准 · 图片是外链，失效自动隐藏 · 不提供实时预订或比价。

**旧版归档**：原行程规划器（Python / FastAPI / 多 Agent）→ [tag](https://github.com/4evour/Tour-Pass/tree/legacy-planner-before-prompt-pivot-20261216) · [archive 分支](https://github.com/4evour/Tour-Pass/tree/archive/legacy-planner-20261216)

</details>
