<div align="center">

# 🧭 Tour Pass

### 一份提示词，一本好看的旅行手册

`v0.3` · 单文件 · 无需部署

</div>

Tour Pass 是一份**单文件 AI 行程排版提示词**。把 [`tourpass.md`](./tourpass.md) 和你的旅行想法交给一个会生成文件的 AI，它会按固定的版式交付一份可直接打开的 `.html` 旅行手册。没有后端、没有数据库、没有 API Key，也不需要注册。

![Tour Pass 泉州三日示例封面](./examples/screenshots/quanzhou-cover.png)

## 开始使用

1. 下载或复制 [`tourpass.md`](./tourpass.md)，作为附件或正文发给 AI（豆包、DeepSeek、ChatGPT、Gemini 等）。
2. 用一句话说清你想去哪、玩几天；可以补充同行人、喜好和节奏，例如：

   > 我想去泉州玩三天，两个人，朋友出行，喜欢古城和寺庙，节奏慢一点。

3. AI 会交付一个 `城市+天数.html`（如 `泉州三日.html`）。保存后双击用浏览器打开，手机也能看；`Ctrl+P` 可打印成 A4。

**Codex / Claude Code 用户**：把 [`skill/tour-pass-itinerary/SKILL.md`](./skill/tour-pass-itinerary/SKILL.md) 放进 skills 目录，直接说「做一份泉州三日手册」即可。

## 它会生成什么

- **杂志式封面**：深绿底与大标题；有合格照片时，照片铺作整个标题区的背景，用渐变过渡到文字区。
- **每日时间轴**：什么时候去哪、停留多久、怎么走；每站附上「地址 / 开放 / 门票 / 预约」事实条和高德地图搜索入口。
- **可收起的每日与备选方案**：每天可点击标题收起，每天末尾有一块默认展开的「备选方案」（下雨 / 太累 / 闭馆排队）。
- **真实照片（可选）**：由有联网能力的 AI 自己搜索并验证，再以外链嵌入。封面图铺满标题区、每天主图与正文等宽、时间轴里的美食图保持小尺寸；找不到合格图片就不放，加载失败自动隐藏。
- **为手机、桌面和 A4 打印三种场景排版**：一个 HTML 文件里包含全部样式和打印前自动展开折叠区的小脚本。

## 仓库内容

| 路径 | 说明 |
|---|---|
| [`tourpass.md`](./tourpass.md) | 主文件：给 AI 的指令、固定 HTML 模板、占位符说明和一个完整的 DAY 示例 |
| [`skill/tour-pass-itinerary/SKILL.md`](./skill/tour-pass-itinerary/SKILL.md) | 与 `tourpass.md` 内容一致的 skill 版本，供 Codex / Claude Code 使用 |
| [`examples/quanzhou-3day.html`](./examples/quanzhou-3day.html) | 按 v0.3 模板填出的泉州三日成品，可直接打开 |
| [`examples/quanzhou-3day.pdf`](./examples/quanzhou-3day.pdf) | 同一份示例的 A4 打印版 |
| [`examples/screenshots/quanzhou-cover.png`](./examples/screenshots/quanzhou-cover.png) | 封面局部预览 |
| [`examples/README.md`](./examples/README.md) | 示例说明、截图与验收要点 |

`tourpass.md` 与 `SKILL.md` 是同一套内容；改其中一份时，两份要一起更新。

## 设计约定

- **版式冻结**：AI 只替换 `{{…}}` 占位符、复制并填写每日区块；模板里的 `<style>`、class 名、标签结构与自带脚本原样保留。
- **内容与事实**：行程要具体、有主线，不堆「值得一去」的套话；开放时间、票价、预约等没把握的信息标「出发前查」，不编造。
- **图片宁缺毋滥**：只用联网核实过的真实照片；不使用 AI 生成图、不用同名异地图。页面不显示作者、许可或「图片来源」块。
- **少而精的图片**：封面 1 张、每天最多 1 张主图，整趟最多 1 张美食图。图片失败时删除整个 figure，不留空框。
- **单文件交付**：一次只交付一个可下载的 `.html`，不把 HTML 贴在聊天里，也不做纯文本 UI 降级。

## 已验证

v0.3 的模板在隔离工作区里试跑过 4 份独立子智能体产出（泉州 ×2、成都四日、西安三日），并对照了一份 Gemini 网页版同提示词产出的泉州三日。5 份产出的 `<style>` 与 `<script>` 均与当前模板逐字节一致，且都没有 `{{` 占位符残留。仓库里的泉州示例通过了 390px / 1280px 视口检查，并导出了 9 页 A4 PDF。

## 已知边界

- AI 生成的事实（开放时间、价格、预约规则）会变，出行前仍需以官方渠道为准。
- 图片是联网 Agent 寻找的外链；不联网、找不到合适图片，或原链接失效时，手册会自动回到纯文字版式。
- 这不是一个实时旅行服务：没有账号、库存、比价、下单或客服。

## 旧版归档

原来的 Tour Pass 行程规划原型（Python / FastAPI / 多 Agent）已归档，不在 `main` 上。完整旧版代码、文档与研究资料可以从下面的 tag 或 archive 分支取出：

- Tag: [`legacy-planner-before-prompt-pivot-20261216`](https://github.com/4evour/Tour-Pass/tree/legacy-planner-before-prompt-pivot-20261216)
- Branch: [`archive/legacy-planner-20261216`](https://github.com/4evour/Tour-Pass/tree/archive/legacy-planner-20261216)

```bash
git checkout legacy-planner-before-prompt-pivot-20261216
```
