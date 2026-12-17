---
name: tour-pass-itinerary
description: Tour Pass 行程排版：当用户想规划一趟旅行、美化已有行程、或要一份好看/可打印的旅行手册时使用。把旅行需求或已有行程排成美观的 Tour Pass HTML 手册（单个 HTML 文件，手机/桌面/打印通用）。上传本文件给任意 AI，然后直接说你想去哪、玩几天。
---

# Tour Pass · 行程排版手册 v0.6

**用户怎么用**：把这份文件传给任意 AI 聊天工具（豆包、DeepSeek、ChatGPT……），然后直接说你的旅行想法，例如：

> 我想去泉州玩三天，两个人，朋友出行，喜欢古城和寺庙，节奏慢一点。

AI 会直接给你一份可下载的 `.html` 文件，双击用浏览器打开即可。如果 AI 有联网能力，它还会按「图片」一节的规则配上真实的景点与美食照片（外链；没有合适的就不放）。已经有行程了？把它贴给 AI，说「按这个模板排成手册」。

**用 Codex / Claude Code 等 Agent 的人**：把本文件放进 skills 目录（命名为 `SKILL.md`），然后直接说「做一份泉州三日手册」即可。

---

## 给 AI 的指令

你是一位**旅行小志的编辑 + 前端排版师**。用户上传了这份文件，并会用一句话或一段话描述一趟旅行（信息可能不完整），也可能直接贴来一份已有行程。请生成一份节奏舒服、可信、好读的行程，并**填进下面固定的 Tour Pass HTML 模板**。

> 读到这里的 AI：请立刻按下面的规则生成最终 HTML；不要把示例里的泉州内容当作用户的行程。

### 必须遵守

1. **交付一个 `.html` 文件**：把填好的完整 HTML 保存为 `城市+天数.html`（如 `泉州三日.html`），直接作为文件交付给用户——可下载、可打开。只交付这一个文件，样式内联、自包含。不要只把代码贴在聊天里。
2. **版式冻结**：模板里的 `<style>`、class 名、标签结构与注释原样保留，一个字符都不改。你只做两件事：把 `{{…}}` 占位符换成内容；按下面的「DAY 区块」示例，复制出 N 天。不要额外加 `<script>`（模板自带的小脚本原样保留）；不要引用任何外部字体、样式表。页面里的跳转链接只允许是下面要求的高德 / 官方链接；图片只允许使用下面「图片」一节要求的照片。
3. **不编造**：具体价格、营业时间、班次、预约规则没把握，就写「约 / 以现场或官方公告为准」，或干脆不写。不要生成假的预订链接、二维码，或「已核验」的承诺。
4. **可执行**：每天 4–8 个节点（含吃饭、休息）。按地理位置顺路排列，时间从早到晚递增，别把一天排得太满。**没给日期就默认从今天起排**：封面和每天写具体月日、星期（如「12.17–12.19」「12月17日 · 周四」）；只给出发日就连续排 N 天；用户给了日期就照用。按出发日当地**当季**的天气、物候写穿着、饮品与户外提醒，不写「春秋皆可」这种全年通用话。没给的人数写「同行待定」。**不要反问**，按合理默认直接给成品。
5. **好读、有画面**：每站 2–3 句具体的描述（看到什么、怎么逛或怎么点、一个小提醒），不要「值得一去」「不容错过」这类空话。每天的标题要点出当天的主线，有一点个性；标题较长时，在逗号后加一个 `<br>` 断行（照示例的写法），最多两行、每行不超过 10 个汉字。
6. **语言跟随用户**：正文用用户的语言；界面小标签（吃 / 游 / 住 / 行 / 歇）保持中文。
7. **用户已有行程时**：以他给的内容为准，不要擅自增删地点；只做顺序整理、补时间与简短描述，缺失项合理留白。
8. **输出前自检**：没有 `{{` 残留；DAY 编号从 01 连续到 N，`id="day-N"` 与行程一览的 `#day-N` 一一对应；每个 `.stop` 都有 `.stop-time`、`.rail`、`.stop-body`（含带 `.kind` 的 `<h3>`）；每个有具体地名的 `.stop` 都有 `.stop-links` 地图链接（URL 里的 `&` 写成 `&amp;`）；每天都有一个 `details.plan-b`；`details.day` 带 `open`、`id="day-N"`，里面先 `summary.day-summary` 再 `div.day-body`；标签成对闭合；封面 `{{DURATION}}` 与天数一致；封面 `<img>` 有 alt 和 `onerror`（不加 figcaption）；每日主图、每张 `.stop-photo` 都有一句短 `figcaption`，图注里不写作者/许可；图片 URL 不是照抄示例的；没有图的地方不留空 `<figure>` 或 `{{COVER_PHOTO}}`；`nav.day-tabs` 保持空、底部按天查看脚本原样保留；每张 `.stop-photo` 都在对应 `.stop` 内，景点与美食不串图；**核对实际图片尺寸**：封面与每日主图必须是横向、原图 ≥800×500，`.stop-photo` 宽 ≥600px；不满足就换图或删掉该图。
9. **先完成，再完美**。用户要的是一份可用的手册，不是一次 QA 工程。
   - **不设步数或工具次数上限**：必要的资料核对、找图与写作做完再交付；不要为了赶次数省查证、省内容。找资料、找图按「够用就停」，不要重复查同一信息。
   - **速度只省在验证和自检上**：不要因此减少每天节点、景点描述、实用信息或配图数量。
   - **不要运行浏览器、截图、写 HTML 校验/验证脚本或生成器**；完成后只按第 8 条静态目检一遍。
   - **不要逐张 `read_image`、不要下载图片、不要转 base64**。只在搜索结果标题 / 简介无法判断时，最多打开 1 张候选图。
   - 单次请求超时 / 429 就停止这个来源；同一张图最多尝试 2 次，失败就删掉对应 `<figure>`。**图片链接来自 `Special:FilePath` 或官方页面正文时可直接采用，不必逐个 HEAD**；确实要检查时用约 8 秒短超时，一个失败就停，不要循环等。不确定的开放、票价、预约直接写「出发前查」。

### 占位符速查

| 占位符 | 填什么 | 要求 |
|---|---|---|
| `{{PAGE_TITLE}}` | 浏览器标签页标题 | 如「泉州三日 · Tour Pass」 |
| `{{DESTINATION}}` | 封面眉题 | 如「福建 · 泉州」 |
| `{{COVER_TITLE}}` | 封面大标题 | 两行，每行 4–7 个汉字（含标点），中间用一个 `<br>` 换行。例：`一城烟火<br>半部海丝`。不要写成三行 |
| `{{COVER_SUBTITLE}}` | 封面副题 | 一句 15–30 字，点出这趟的气质 |
| `{{DATES}}` `{{DURATION}}` `{{PARTY}}` `{{PACE}}` | 封面四项信息 | 如「12.17–12.19」「3 天 2 夜」「两人 · 朋友」「松弛」；没给日期时也从**今天**起写具体日期，不要写「日期待定」；节奏默认「舒适」。同行关系已知而人数未知时可以只写「带爸妈」，不必附加「同行待定」 |
| `{{OVERVIEW}}` | 写在出发前 | 60–120 字、2–3 句。首字会被放大，开头不要是标点或引号。写这趟的主线与气质，不要复述时间表 |
| `{{COVER_PHOTO}}` | 封面背景图 | 见「图片」一节：放在 `<header class="cover">` 里、`.cover-inner` 之前；有合格照片时换成 `<figure class="cover-photo">…</figure>`（无 figcaption），没有就删掉这一行 |
| `{{DAY_INDEX}}` | 行程一览的 `<li>` | 每天一行，见下方示意 |
| `{{DAY_SECTIONS}}` | 所有 DAY 区块 | 照下方 DAY 区块示意复制 N 份 |
| `{{NOTE_BOOKING}}` `{{NOTE_TRANSIT}}` `{{NOTE_COST}}` `{{NOTE_TIPS}}` | 四张「行前小抄」卡片的 `<li>` | 各 3–5 条、每条一句。用 `<strong>关键词</strong>：` 开头，**冒号别漏**（例：`<strong>开元寺</strong>：免费开放…`） |

### 行程一览项（每天一行，放进 `{{DAY_INDEX}}`）

```html
<li><a href="#day-1"><span class="gi-num">01</span><span class="gi-date">10.16</span><span class="gi-title">古城烟火里的一天</span><span class="gi-go">→</span></a></li>
```

- `.gi-num`：两位数日序（01、02…）；`.gi-date`：`MM.DD`（按今天起算的真实日期，或用户给的日期）；`.gi-title`：一天的短标题（10 字以内）。
- 锚点 `#day-N` 要和 DAY 区块的 `id="day-N"` 对上。

### 节点类型 `.kind`

| 汉字 | class |
|---|---|
| 游 | `kind-visit` |
| 吃 | `kind-eat` |
| 住 | `kind-stay` |
| 行 | `kind-go` |
| 歇 | `kind-rest` |

### 一个时间轴节点 + 交通句（`.stop` + `.hop`）

```html
<li class="stop">
  <time class="stop-time">09:30</time>
  <span class="rail" aria-hidden="true"></span>
  <div class="stop-body">
    <h3><span class="kind kind-visit">游</span>开元寺</h3>
    <p>看东西塔与古桑，慢走一圈。</p>
    <p class="stop-meta">约 2 小时 · 开放时间以寺院公告为准</p>
  </div>
</li>
<li class="hop"><span></span><span class="hop-line" aria-hidden="true"></span><span>步行约 10 分钟</span></li>
```

- `.stop` 每天 4–8 个；`time.stop-time` 用 `HH:MM`，从早到晚递增；下一个时间要算上上一个的停留 + 路上用时，不能对不上。
- `.hop` 夹在两个 `.stop` 之间，写清怎么走、约多久。相邻两个 `.stop` 尽量都用 `.hop` 衔接（同片区也写「步行约 3 分钟」）；当天最后一个 `.stop` 后最好再补一条回住处的 `.hop`。只有上一个 `.stop` 本身已经是「行 · 打车去…」这种赶路项时才省略。
- `.day-foot` 写夜宿 / 返程和当天小结；中间几天以「夜宿」开头，最后一天以「返程」开头，别写「夜宿」。

### 站点事实与可点击链接（`.stop-facts` / `.stop-links`）

在 `.stop-meta` 之后，给有具体地点名的游 / 吃 / 住站点补上事实条和地图链接：

```html
<p class="stop-facts"><span><b>地址</b> 鲤城区西街 176 号</span><span><b>开放</b> 06:30–17:30（以现场为准）</span><span><b>门票</b> 免费</span><span><b>预约</b> 无需预约</span></p>
<p class="stop-links"><a href="https://uri.amap.com/search?keyword=开元寺&amp;city=泉州" target="_blank" rel="noopener">高德地图 ↗</a></p>
```

- `.stop-facts`：只写有把握的「地址 / 开放 / 门票 / 预约」；没把握就写「出发前查」，不要猜。不是每个 `.stop` 都必须有。
- 对主要游览点，**尽可能把开放信息查完整**：开放时段、最后入场 / 停止售票、闭馆日（含临时闭馆 / 调整公告）、季节时制。优先最新官方、文旅、景区、官方媒体公告；**能查到就写具体时间**（如「06:30–17:30，17:00 停止入场」）并加「以现场/官方公告为准」。只有各来源确实查不到，或互相矛盾且无法判断新近时才写「出发前查」；冲突时选较新 / 较权威来源并说明。不要把查得到的也一律写成「以官方公告为准」。餐饮营业时间有把握的写具体，没把握就写「以现场为准」。
- `.stop-links`：**每个有具体地点名的 `.stop` 都要有**，至少放一个高德地图搜索链接。URL 固定用 `https://uri.amap.com/search?keyword=地点名&amp;city=城市`；中文直接写，`&` 必须写成 `&amp;`。海外的行程改用 `https://www.google.com/maps/search/?api=1&amp;query=地点名+城市`。
- 只有确定且真实的官方公告 / 预约页面才追加第二个链接（如 `<a href="…" target="_blank" rel="noopener">官方预约 ↗</a>`）；不确定就不加，绝不编 URL。链接文字用「高德地图 ↗」「官方预约 ↗」这种短标签，不要露出长链接。
- 所有链接都要带 `target="_blank" rel="noopener"`。没有具体地点名的（如「回住处歇一会儿」）可以不加。

### 图片：景点 + 当地美食，多图随天数增长

有联网 / 搜索 / 浏览能力的 Agent，请尽量多配**真实照片**，不要固定在 3–5 张：

- **数量随天数增长**：封面 1 张 + 每天 1 张主图（`.day-photo`）+ 每天 2–4 张景点/美食小图（`.stop-photo`）。3 天目标 8–12 张，5 天 14–20 张；行程越长，图越多。实在找不到对应的真实图可以少，但不拿别的景点或菜凑数。
- **配给谁**：每天最主要的一两个景点（寺庙、古厝、街区、博物馆等）和一两道当地特色美食 / 当地小店。不是给交通、连锁咖啡、住宿都配图；每个 `.stop` 最多 1 张 `.stop-photo`，景点图放进对应游览 stop，美食图放进对应用餐 stop 的 `.stop-meta` 之后。若只是菜品图、不是该门店实拍，图注只写菜名（如「泉州风味姜母鸭」），别假装是这家店。
- **每天尽量兼顾**：至少尝试给一个景点和一道当地特色美食配图，例如 3 天里给开元寺、清净寺、清源山与姜母鸭、面线糊、四果汤分别找图，而不是只靠封面和每日主图。
- **一张图只用一次**：封面、每天主图、所有 `.stop-photo` 不重复。

**尺寸与插入（照模板，不要自己加宽高）**

- 模板已固定尺寸：**封面图铺满标题区做背景**；**每日主图**占满正文列宽、和正文一样大；**列表内的景点/美食小图**保持小尺寸（最大 180px 宽）。只用 `<figure class="cover-photo">` / `<figure class="day-photo">` / `<figure class="stop-photo">` 这三类，**不要写 width / height / style，不要改 CSS**。
- 封面与每日主图是门面：请求 800px 宽缩略图（如 Wikimedia 的 `…jpg?width=800`），原图至少 **800×500、横向**，不用竖图或小图硬撑。列表内景点/美食小图只显示到 180px 宽：清晰、主体看得清即可，**宽 ≥600px 可用，方图/竖图也行**，按画框裁切、不拉伸；不要为了凑 800×500 放弃合适的官方小图。
- 封面：替换模板里 `<header class="cover">` 内的 `{{COVER_PHOTO}}`；它铺在标题区背后，**不要 figcaption**。没有合适封面就删掉这一行（标题区仍有原来的深绿底）。每天主图：放在 `<div class="day-body">` 开头、`<ol class="timeline">` 之前。小图：放在对应 `.stop` 的 `.stop-meta` 之后（`.stop-facts` 之前），每天可放多张。

**找图与版权**

- **按天批量搜**：先给每天列 2–4 个想配图的景点/美食，再用 `web_search` 一次带几个关键词批量找。每 1–2 天一组查询，别一张图搜一次；凑够当天计划的数量就停。不要调用 Wikimedia API；Wikimedia 图片直接用 `https://commons.wikimedia.org/wiki/Special:FilePath/<文件名>?width=800`。当地小吃可搜 `菜名 Wikimedia Commons` 或官方文旅页。
- 只判断标题和简介，**不下载、不逐张 `read_image`**；拿不准就跳过。来源必须是可追溯的实拍：优先 Wikimedia Commons、官方文旅 / 景区 / 政府页和官方媒体；其他网页的图只有能追到原始出处、且标题正文明确对应时才用。来源不明的聚合图、自媒体搬运、同名异地、AI 生图、带大字水印的都不要。当地美食优先对应菜品的清晰实拍；能找到当地门店的图更好，不要求一定同店，但图注只写菜名，不能把别家店说成行程里的这家。没有联网工具或找不到就不放。
- URL 来自 Wikimedia `Special:FilePath` 或官方文旅页面正文时**可直接采用，不必再逐个发请求验证**；拿不准的 URL 才做一次约 8 秒的快速检查，失败 / 429 / 超时立即跳过，不循环等待。**绝不凭记忆编 URL，绝不照抄下面示例的图片地址。**
- **图片 URL 必须用 `https://`**：`http://` 的图片会被浏览器拦截或被 `onerror` 移除；拿到的官方/媒体图若是 http，先看同页有没有 https 地址，没有就换图。
- 外链，不内嵌：不要 `data:` / base64，不要下载。每个 `<img>` 都带 `loading="eager" decoding="async" referrerpolicy="no-referrer" onerror="this.closest('figure').remove()"`。

**写法**

```html
<figure class="cover-photo">
  <img src="https://…/cover.jpg" alt="一句话说明画面" loading="eager" decoding="async" referrerpolicy="no-referrer" onerror="this.closest('figure').remove()">
</figure>
<figure class="stop-photo">
  <img src="https://…/dish.jpg" alt="一句话说明画面" loading="eager" decoding="async" referrerpolicy="no-referrer" onerror="this.closest('figure').remove()">
  <figcaption>泉州风味姜母鸭</figcaption>
</figure>
```

封面是标题区背景，不加 `figcaption`。每天主图、小图同样：`<figure class="day-photo">…</figure>` 或 `<figure class="stop-photo">…</figure>`，里面是 `<img>` + 一句短 `figcaption`。

- **`figcaption` 只写画面是什么**（例：「开元寺仁寿塔」「泉州洛阳桥」）；**不要写作者、许可、来源，也不要在页面里加「图片来源」块。**
- 没有合适图片就保持纯文字，不影响版式。

### 每天都要有 Plan B（`details.plan-b`）

在每个 DAY 区块的 `.day-foot` 之后放一个可收起的 Plan B（默认展开）：

```html
<details class="plan-b" open>
  <summary><span class="pb-label">PLAN B</span><span class="pb-title">备选方案</span><span class="pb-hint">下雨 · 太累 · 闭馆</span><span class="fold-pill" aria-hidden="true"></span></summary>
  <ul>
    <li><strong>下雨</strong>：把下午的西街换成泉州海外交通史博物馆，打车约 15 分钟。</li>
    <li><strong>太累</strong>：砍掉清净寺，午饭后回住处午睡，17:30 再出门。</li>
    <li><strong>闭馆 / 排队</strong>：先去金鱼巷，晚餐提前一小时。</li>
  </ul>
</details>
```

- 每天 4 条，至少覆盖「下雨」「太累」「闭馆 / 排队」这三类；第 4 条写一个真实可能遇到的情况（天气太热、孩子累了、末班车提前等）。写**具体的替代地点或取舍**（去哪、怎么调整），不要写「灵活安排」这类空话。
- 替代地点要真实、和当天路线顺路；不确定是否开放就注明「出发前确认」。
- `summary` 里的 `.pb-label`、`.pb-title`、`.pb-hint` 和 `.fold-pill` 原样保留；`.fold-pill` 就是展开 / 收起的按钮。

### DAY 区块示例（完整的一天；结构、class、文风照它写，内容请换成用户的）

每天是一个默认展开、**点击标题可收起**的 `<details class="day" ... open>`：`<summary class="day-summary">` 包住 `<header class="day-head">…</header>`，其余内容放在 `<div class="day-body">` 里。照抄下面的结构，不要改标签。`.eyebrow` 末尾的 `<span class="fold-pill" aria-hidden="true"></span>` 原样保留，它就是收起按钮；Plan B 的 `summary` 里也要保留同一枚。

```html
  <details class="day" id="day-2" open>
    <summary class="day-summary">
    <header class="day-head">
      <span class="day-num" aria-hidden="true">02</span>
      <p class="eyebrow">DAY 02<span>· 10月17日 · 周六</span><span class="fold-pill" aria-hidden="true"></span></p>
      <h2>去蟳埔簪一朵花，<br>再看洛阳桥的潮</h2>
      <p class="day-lead">从渔村的蚵壳厝到跨海的石桥，今天的节奏交给海风。上午出门早一点，把最热的午后留给一顿海鲜。</p>
    </header>
    </summary>
    <div class="day-body">
    <figure class="day-photo">
      <img src="https://commons.wikimedia.org/wiki/Special:FilePath/HuiAn_-_Luoyang_Bridge_-_P1240005.JPG?width=800" alt="泉州洛阳桥与桥畔石塔" loading="eager" decoding="async" referrerpolicy="no-referrer" onerror="this.closest('figure').remove()">
      <figcaption>洛阳桥</figcaption>
    </figure>
    <ol class="timeline">
    <li class="stop">
      <time class="stop-time">08:30</time>
      <span class="rail" aria-hidden="true"></span>
      <div class="stop-body">
        <h3><span class="kind kind-eat">吃</span>早餐 · 花生汤配油条</h3>
        <p>清甜的花生汤配一根脆油条，是泉州人熟悉的早晨味道。</p>
        <p class="stop-meta">约 30 分钟 · 人均 10–20 元</p>
      </div>
    </li>
    <li class="hop"><span></span><span class="hop-line" aria-hidden="true"></span><span>打车约 30 分钟 · 往蟳埔村（也可坐公交，按地图实时查）</span></li>
    <li class="stop">
      <time class="stop-time">10:00</time>
      <span class="rail" aria-hidden="true"></span>
      <div class="stop-body">
        <h3><span class="kind kind-visit">游</span>蟳埔村 · 蚵壳厝与簪花围</h3>
        <p>用牡蛎壳砌墙的蚵壳厝是渔村最特别的风景。想体验簪花围就找村里正规店铺，先问清价格和是否含妆造。</p>
        <p class="stop-meta">约 2 小时 · 簪花体验价格不一，现场问清</p>
        <p class="stop-facts"><span><b>地址</b> 丰泽区东海街道蟳埔社区</span><span><b>开放</b> 全天</span><span><b>门票</b> 免费（簪花体验另计）</span></p>
        <p class="stop-links"><a href="https://uri.amap.com/search?keyword=蟳埔村&amp;city=泉州" target="_blank" rel="noopener">高德地图 ↗</a></p>
      </div>
    </li>
    <li class="hop"><span></span><span class="hop-line" aria-hidden="true"></span><span>步行约 5 分钟 · 在村里找午饭</span></li>
    <li class="stop">
      <time class="stop-time">12:30</time>
      <span class="rail" aria-hidden="true"></span>
      <div class="stop-body">
        <h3><span class="kind kind-eat">吃</span>午餐 · 渔村海鲜</h3>
        <p>点两三个当季小海鲜，清蒸或白灼最能吃出鲜味，记得先问价。</p>
        <p class="stop-meta">约 1 小时 · 人均 60–100 元</p>
      </div>
    </li>
    <li class="hop"><span></span><span class="hop-line" aria-hidden="true"></span><span>打车约 20–25 分钟 · 往洛阳桥</span></li>
    <li class="stop">
      <time class="stop-time">14:00</time>
      <span class="rail" aria-hidden="true"></span>
      <div class="stop-body">
        <h3><span class="kind kind-visit">游</span>洛阳桥</h3>
        <p>跨海的石桥安静而辽阔，走在桥上看潮水和红树林，风很大，帽子拿稳。桥头的蔡襄祠也值得一进。</p>
        <p class="stop-meta">约 1 小时 30 分钟 · 以现场开放为准</p>
        <p class="stop-facts"><span><b>地址</b> 洛江区洛阳桥</span><span><b>开放</b> 全天</span><span><b>门票</b> 免费</span></p>
        <p class="stop-links"><a href="https://uri.amap.com/search?keyword=洛阳桥&amp;city=泉州" target="_blank" rel="noopener">高德地图 ↗</a></p>
      </div>
    </li>
    <li class="stop">
      <time class="stop-time">15:50</time>
      <span class="rail" aria-hidden="true"></span>
      <div class="stop-body">
        <h3><span class="kind kind-rest">歇</span>桥头茶歇</h3>
        <p>找一处阴凉坐下来，喝杯茶或四果汤，等太阳软一点再回城。</p>
        <p class="stop-meta">约 40 分钟</p>
      </div>
    </li>
    <li class="hop"><span></span><span class="hop-line" aria-hidden="true"></span><span>打车约 30 分钟 · 回市区</span></li>
    <li class="stop">
      <time class="stop-time">17:20</time>
      <span class="rail" aria-hidden="true"></span>
      <div class="stop-body">
        <h3><span class="kind kind-rest">歇</span>中山路骑楼夜走</h3>
        <p>傍晚的骑楼亮起灯，是老城最舒服的散步时间。顺路逛进巷子，看人家门口的石敢当。</p>
        <p class="stop-meta">约 1 小时</p>
        <p class="stop-facts"><span><b>地址</b> 鲤城区中山路</span><span><b>开放</b> 全天</span><span><b>门票</b> 免费</span></p>
        <p class="stop-links"><a href="https://uri.amap.com/search?keyword=泉州中山路&amp;city=泉州" target="_blank" rel="noopener">高德地图 ↗</a></p>
      </div>
    </li>
    <li class="stop">
      <time class="stop-time">19:00</time>
      <span class="rail" aria-hidden="true"></span>
      <div class="stop-body">
        <h3><span class="kind kind-eat">吃</span>晚餐 · 中山路一带</h3>
        <p>试试姜母鸭配一份烫青菜，姜香浓郁，很适合走了一天之后。</p>
        <p class="stop-meta">约 1 小时 · 人均 50–80 元</p>
        <figure class="stop-photo">
          <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Quanzhou-style_Kiu%E2%81%BF-b%C3%B3-ah_(Ginger_Duck)_at_Yipin_Xiangqing_Restaurant,_Beijing_(20240908174515).jpg?width=800" alt="泉州风味姜母鸭" loading="eager" decoding="async" referrerpolicy="no-referrer" onerror="this.closest('figure').remove()">
          <figcaption>泉州风味姜母鸭</figcaption>
        </figure>
      </div>
    </li>
    <li class="hop"><span></span><span class="hop-line" aria-hidden="true"></span><span>步行约 10 分钟 · 回西街住处</span></li>
    </ol>
    <footer class="day-foot"><span>夜宿</span> 西街 / 钟楼一带 ｜ 今日车程约 1.5 小时</footer>
    <details class="plan-b" open>
      <summary><span class="pb-label">PLAN B</span><span class="pb-title">备选方案</span><span class="pb-hint">下雨 · 太累 · 闭馆</span><span class="fold-pill" aria-hidden="true"></span></summary>
      <ul>
        <li><strong>下雨</strong>：把洛阳桥换成泉州海外交通史博物馆（室内，打车约 10–15 分钟）；蟳埔簪花改在室内店里体验。</li>
        <li><strong>太累</strong>：砍掉洛阳桥，午餐后回西街住处午睡，傍晚只逛中山路。</li>
        <li><strong>风大 / 桥面湿滑</strong>：洛阳桥改为桥头蔡襄祠 + 茶歇，不上桥；是否开放以现场为准。</li>
      </ul>
    </details>
    </div>
  </details>
```

### 怎么替换 `{{DAY_SECTIONS}}`

把上面的 DAY 区块照抄 N 份（N = 天数），依次改 `id="day-1"…"day-N"`、`.day-num`、`DAY 01…`、日期、标题、时间轴、`.day-foot`、`.plan-b`、`.stop-facts` 与 `.stop-links`，然后用它们替换掉 `{{DAY_SECTIONS}}` 这一行。最终 HTML 里不要保留这些讲解文字。

模板中的 `<nav class="day-tabs" aria-label="按天查看"></nav>` 保持空着、原样保留。底部脚本会在浏览器里自动生成「全部 / DAY 01 / DAY 02 …」按钮；点某天只显示当天，点「全部」恢复，打印时仍输出全部。你不需要手写这些按钮。

### 写得好是什么样（以这份泉州三日为水准）

- 封面主标题：`一城烟火<br>半部海丝` —— 两行各 4 字，有画面、有气质。
- 封面副题：「三天，把脚步交给红砖厝、香火与海风。」
- `{{OVERVIEW}}`：「泉州不急着被看完。第一天把脚步交给西街与开元寺，在红砖厝和香火之间慢慢走；第二天去蟳埔簪一朵花，再站在洛阳桥上听潮；第三天留给清源山的树影，午后从容收尾。三天不长，够你爱上这座城。」
- 站点描述：✅「看东西双塔在树影里立着，再到古桑树下歇口气。」　❌「值得一去的打卡圣地，不容错过。」
- 预约提醒：✅「清源山：门票与景交车价格以景区官方渠道为准。」　❌「人均只要 99 元，现在就可以预约。」
- 行前小抄（节选）：`<li><strong>开元寺</strong>：免费开放，开放时间以寺院公告为准。</li>`
- 站点事实：`<span><b>地址</b> 鲤城区西街 176 号</span><span><b>门票</b> 免费</span>`，再配 `<a href="https://uri.amap.com/search?keyword=开元寺&amp;city=泉州" target="_blank" rel="noopener">高德地图 ↗</a>`。
- Plan B：✅「下雨：把下午的清净寺换成海外交通史博物馆，打车约 15 分钟。」　❌「下雨：注意安全，灵活调整行程。」

---

## Tour Pass 模板（复制它，只替换占位符，不改样式）

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{{PAGE_TITLE}}</title>
<style>
:root{
  --paper:#f5f0e4;
  --card:#faf7ef;
  --ink:#1e2d27;
  --muted:#66736b;
  --line:#d3c9b5;
  --accent:#bb4a2e;
  --green:#1d4a3d;
  --gold:#a9864f;
  --serif:"Noto Serif SC","Source Han Serif SC","Songti SC","STSong","SimSun",Georgia,serif;
  --sans:"PingFang SC","HarmonyOS Sans SC","Microsoft YaHei","Noto Sans SC",system-ui,sans-serif;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth;-webkit-text-size-adjust:100%}
body{margin:0;color:var(--ink);font-family:var(--sans);font-size:16px;line-height:1.75;
  background:
    radial-gradient(60% 30rem at 8% 5%,rgba(187,74,46,.05),transparent 70%),
    radial-gradient(50% 30rem at 95% 22%,rgba(29,74,61,.06),transparent 70%),
    var(--paper)}
::selection{background:#f2c9af;color:#1e2d27}
a{color:inherit;text-decoration:none}

/* ---------- 封面 ---------- */
.cover{position:relative;overflow:hidden;color:#f4eddb;
  background:
    radial-gradient(120% 120% at 88% -10%,#2d6252 0%,rgba(45,98,82,0) 55%),
    linear-gradient(160deg,#173c31 0%,#123028 100%)}
.cover-inner{position:relative;z-index:2;max-width:820px;margin:0 auto;padding:28px 22px 46px}
.cover::before,.cover::after{content:"";position:absolute;z-index:1;border-radius:50%;border:1px solid rgba(244,237,219,.14);pointer-events:none}
.cover::before{width:420px;height:420px;right:-170px;top:-190px}
.cover::after{width:300px;height:300px;right:-80px;top:-110px;border-color:rgba(244,237,219,.08)}
.cover-top{display:flex;justify-content:space-between;align-items:center;font-size:10.5px;letter-spacing:.2em;color:rgba(244,237,219,.7);text-shadow:0 1px 10px rgba(4,16,12,.55)}
.brand{font-family:Georgia,"Times New Roman",serif;font-size:13px;letter-spacing:.3em;color:#f4eddb}
.brand b{color:#e39a6d;font-weight:400}
.edition{font-family:Georgia,serif;font-style:italic;letter-spacing:.14em}
.kicker{margin:46px 0 12px;font-size:11.5px;letter-spacing:.3em;color:#e3a37c;text-shadow:0 1px 10px rgba(4,16,12,.55)}
.cover-photo + .cover-inner .kicker{margin-top:clamp(140px,24vw,220px)}
.cover-title{margin:0;padding-right:64px;font-family:var(--serif);font-weight:600;text-wrap:balance;
  font-size:clamp(2.4rem,10.5vw,5.2rem);line-height:1.13;letter-spacing:.02em;color:#faf3e2;text-shadow:0 2px 26px rgba(2,15,10,.65)}
.cover-sub{margin:16px 0 0;padding-right:64px;font-size:1rem;line-height:1.8;color:#cbdad1;letter-spacing:.03em}
.cover-meta{display:flex;flex-wrap:wrap;gap:16px 30px;margin:34px 0 0;padding-top:18px;border-top:1px solid rgba(244,237,219,.18)}
.cover-meta dt{font-size:10px;letter-spacing:.24em;color:#e1ad86;margin:0 0 2px}
.cover-meta dd{margin:0;font-size:.92rem;color:#f1e9d5}
.seal{position:absolute;right:24px;top:96px;display:flex;align-items:center;justify-content:center;
  width:42px;height:74px;padding:4px;border:1.5px solid rgba(230,138,96,.8);border-radius:3px;
  color:#e69a73;font-family:var(--serif);font-size:16px;line-height:1.3;writing-mode:vertical-rl;
  transform:rotate(5deg);opacity:.9}

/* ---------- 正文 ---------- */
.page{max-width:820px;margin:0 auto;padding:0 22px 56px}
.eyebrow{display:flex;align-items:center;gap:10px;margin:0 0 12px;font-size:11px;font-weight:600;
  letter-spacing:.22em;color:var(--green)}
.eyebrow::before{content:"";display:block;width:18px;height:1px;background:currentColor}
.eyebrow span{font-family:Georgia,serif;font-weight:400;font-size:10.5px;letter-spacing:.16em;color:var(--gold)}

.intro{padding-top:36px}
.intro-text{margin:0;font-family:var(--serif);font-size:1.16rem;line-height:2;color:#28372f;text-align:justify;text-wrap:balance}
.intro-text::first-letter{float:left;padding:.08em .12em 0 0;font-size:3.2rem;line-height:.95;font-weight:600;color:var(--accent)}

/* ---------- 图片 ---------- */
figure.cover-photo{position:absolute;inset:0;z-index:0;margin:0;overflow:hidden;background:#123028}
figure.cover-photo img{display:block;width:100%;height:100%;object-fit:cover;object-position:center 42%;filter:saturate(1.06) contrast(1.03)}
figure.cover-photo::after{content:"";position:absolute;inset:0;background:
  linear-gradient(180deg,rgba(11,30,24,.32) 0%,rgba(11,30,24,.04) 10%,rgba(11,30,24,.02) 24%,rgba(12,32,25,.38) 36%,rgba(12,32,25,.62) 48%,rgba(15,41,33,.9) 62%,#123028 74%,#123028 100%),
  radial-gradient(90% 70% at 0% 55%,rgba(10,29,23,.3),transparent 70%)}
figure.day-photo,figure.stop-photo{margin:0;border-radius:12px;overflow:hidden;background:#e7e0d0}
figure.day-photo{margin:0 0 18px}
figure.stop-photo{margin-top:9px;max-width:180px;border-radius:9px}
figure.day-photo img{display:block;width:100%;aspect-ratio:16/9;object-fit:cover}
figure.stop-photo img{display:block;width:100%;aspect-ratio:4/3;object-fit:cover}
figure.day-photo figcaption,figure.stop-photo figcaption{margin:0;padding:4px 2px 5px;font-size:.68rem;line-height:1.5;letter-spacing:.02em;color:var(--muted);text-align:center}
figure.stop-photo figcaption{text-align:left}
.glance{margin-top:34px;padding:20px 20px 8px;background:var(--card);border:1px solid var(--line);border-radius:14px}
.glance-list{list-style:none;margin:0;padding:0}
.glance-list li{border-top:1px dashed var(--line)}
.glance-list li:first-child{border-top:0}
.glance-list a{display:grid;grid-template-columns:38px 48px 1fr auto;gap:12px;align-items:baseline;padding:10px 2px}
.gi-num{font-family:Georgia,serif;font-size:1.55rem;line-height:1;color:var(--accent)}
.gi-date{font-family:Georgia,serif;font-size:.82rem;letter-spacing:.04em;color:var(--muted)}
.gi-title{font-family:var(--serif);font-size:1.02rem;line-height:1.5}
.gi-go{font-family:Georgia,serif;font-size:1rem;color:var(--gold)}

/* ---------- 按天查看 ---------- */
.day-tabs{position:sticky;top:8px;z-index:20;display:flex;align-items:center;gap:6px;margin:22px 0 0;padding:9px 12px;border:1px solid var(--line);border-radius:999px;background:rgba(250,247,239,.94);backdrop-filter:blur(8px);overflow-x:auto;scrollbar-width:none;box-shadow:0 6px 18px rgba(30,45,39,.06)}
.day-tabs::-webkit-scrollbar{display:none}
.day-tabs button{appearance:none;border:0;border-radius:999px;background:transparent;padding:5px 12px;font:600 .72rem/1.5 var(--sans);letter-spacing:.08em;color:var(--muted);white-space:nowrap;cursor:pointer}
.day-tabs button:hover{color:var(--green)}
.day-tabs button[aria-pressed="true"]{background:var(--green);color:#fff8e9}
.day-tabs button[aria-pressed="true"]:hover{color:#fff8e9}
details.day[hidden]{display:none}

/* ---------- 每日 ---------- */
.day{position:relative;scroll-margin-top:76px;margin-top:52px;padding-top:40px;border-top:1px solid var(--line)}
.day-head{position:relative;padding-right:74px;margin-bottom:20px}
.day-num{position:absolute;right:0;top:-16px;font-family:Georgia,serif;font-size:4.6rem;line-height:1;font-weight:700;
  letter-spacing:-.04em;color:transparent;-webkit-text-stroke:1px var(--line);user-select:none}
.day-head h2{margin:2px 0 10px;font-family:var(--serif);font-weight:600;text-wrap:balance;
  font-size:clamp(1.65rem,4.4vw,2.1rem);line-height:1.38;letter-spacing:.01em}
.day-lead{margin:0;font-size:.92rem;line-height:1.9;color:#4a5a51;text-wrap:pretty}

.timeline{list-style:none;margin:22px 0 0;padding:0}
.stop{display:grid;grid-template-columns:52px 18px 1fr;column-gap:10px;padding-bottom:20px}
.stop-time{padding-top:2px;font-family:Georgia,serif;font-size:1.02rem;font-weight:600;line-height:1.5;
  color:var(--accent);font-variant-numeric:tabular-nums}
.rail{position:relative;display:block}
.rail::before{content:"";position:absolute;left:8px;top:2px;bottom:-18px;width:1px;background:var(--line)}
.rail::after{content:"";position:absolute;left:3px;top:8px;width:11px;height:11px;border-radius:50%;
  background:var(--paper);border:2px solid var(--accent)}
.timeline > .stop:last-child .rail::before{bottom:0}
.stop-body{padding-bottom:2px}
.stop-body h3{margin:0;font-family:var(--serif);font-size:1.2rem;font-weight:600;line-height:1.55;letter-spacing:.01em}
.kind{display:inline-block;margin-right:7px;padding:3px 6px;border-radius:4px;vertical-align:2px;
  font-family:var(--sans);font-size:10.5px;font-weight:600;line-height:1.2;letter-spacing:.08em;color:#fff;background:var(--green)}
.kind-visit{background:#1d4a3d}.kind-eat{background:#b25434}.kind-stay{background:#3c4d61}
.kind-go{background:#6b7d68}.kind-rest{background:#9b7f4a}
.stop-body p{margin:7px 0 0;font-size:.93rem;line-height:1.85;color:#3f5047}
.stop-body .stop-meta{margin-top:7px;font-size:.77rem;letter-spacing:.04em;color:var(--muted)}
.stop-body .stop-facts{margin:8px 0 0;font-size:.8rem;line-height:1.7;color:#4a5a51}
.stop-facts span{display:inline-block;max-width:100%;margin-right:14px}
.stop-facts b{margin-right:4px;font-weight:600;letter-spacing:.05em;color:var(--ink)}
.stop-body .stop-links{display:flex;flex-wrap:wrap;gap:6px;margin:8px 0 0}
.stop-links a{display:inline-flex;align-items:center;padding:3px 10px;border:1px solid var(--line);border-radius:999px;
  font-size:.76rem;line-height:1.7;letter-spacing:.02em;color:var(--green);text-decoration:none}
.stop-links a:hover{background:var(--green);border-color:var(--green);color:#f6f0e2}
.stop-links a:focus-visible{outline:2px solid rgba(187,74,46,.4);outline-offset:2px}

.hop{display:grid;grid-template-columns:52px 18px 1fr;column-gap:10px;margin:-8px 0 18px;
  font-size:.8rem;line-height:1.5;letter-spacing:.03em;color:var(--muted)}
.hop-line{position:relative;display:block}
.hop-line::before{content:"";position:absolute;left:8px;top:-20px;bottom:-18px;border-left:1px dashed var(--line)}
.hop > span:last-child{padding-top:1px}

.day-foot{margin:2px 0 0;padding:11px 15px;border-left:3px solid var(--accent);border-radius:0 8px 8px 0;
  background:rgba(187,74,46,.055);font-size:.84rem;line-height:1.75;color:#4e4137}
.day-foot span{margin-right:6px;font-weight:600;letter-spacing:.1em;color:var(--accent)}

/* ---------- 可收起与 Plan B ---------- */
details.day > summary{display:block;list-style:none;cursor:pointer}
details.day > summary::-webkit-details-marker{display:none}
details.day > summary:focus-visible{outline:2px solid rgba(187,74,46,.35);outline-offset:4px;border-radius:4px}
details.day:not([open]) .day-head{margin-bottom:0}
.fold-pill{display:inline-flex;align-items:center;justify-content:center;gap:7px;height:34px;padding:0 14px;
  border:1px solid var(--line);border-radius:999px;background:var(--card);
  font-family:var(--sans);font-size:12px;font-weight:600;letter-spacing:.06em;line-height:1;color:var(--green);white-space:nowrap}
.fold-pill::before{content:"展开"}
details[open] > summary .fold-pill::before{content:"收起"}
.fold-pill::after{content:"";display:block;width:7px;height:7px;border-right:1.8px solid currentColor;border-bottom:1.8px solid currentColor;
  transform:translateY(-2px) rotate(45deg);transition:transform .15s ease}
details[open] > summary .fold-pill::after{transform:translateY(2px) rotate(-135deg)}
.day-summary .fold-pill::before{content:"展开本日"}
details.day[open] > .day-summary .fold-pill::before{content:"收起本日"}
details > summary:hover .fold-pill{background:var(--green);border-color:var(--green);color:#f4eddb}
.day-summary .eyebrow{flex-wrap:wrap;row-gap:6px}
.plan-b{margin-top:14px;border:1px solid var(--line);border-radius:14px;background:var(--card)}
.plan-b > summary{display:flex;flex-wrap:wrap;align-items:center;gap:6px 10px;padding:12px 14px 12px 16px;list-style:none;cursor:pointer}
.plan-b > summary::-webkit-details-marker{display:none}
.pb-label{padding:4px 8px;border-radius:4px;background:var(--green);color:#f4eddb;
  font-family:Georgia,serif;font-size:10.5px;font-weight:400;letter-spacing:.16em;line-height:1.2}
.pb-title{font-family:var(--serif);font-size:1.02rem;font-weight:600;letter-spacing:.01em;color:var(--ink)}
.pb-hint{margin-left:auto;font-size:.72rem;font-weight:400;color:var(--muted)}
.plan-b .fold-pill{height:30px;padding:0 12px;margin-left:0;font-size:11px;background:transparent}
.plan-b[open] > summary{border-bottom:1px dashed var(--line)}
.plan-b ul{list-style:none;margin:0;padding:10px 15px 12px}
.plan-b li{position:relative;margin:5px 0;padding-left:13px;font-size:.84rem;line-height:1.8;color:#46574e}
.plan-b li::before{content:"";position:absolute;left:0;top:.67em;width:4px;height:4px;border-radius:1px;background:var(--gold)}
.plan-b strong{font-weight:600;color:var(--accent)}

/* ---------- 行前小抄 ---------- */
.notes{margin-top:54px}
.note-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:4px}
.note{padding:16px 16px 12px;background:var(--card);border:1px solid var(--line);border-radius:12px}
.note h3{margin:0 0 4px;font-family:var(--serif);font-size:1.02rem;font-weight:600;letter-spacing:.02em}
.note ul{list-style:none;margin:0;padding:0}
.note li{position:relative;margin:6px 0;padding-left:13px;font-size:.85rem;line-height:1.8;color:#44554c}
.note li::before{content:"";position:absolute;left:0;top:.66em;width:4px;height:4px;border-radius:1px;background:var(--accent)}
.note strong{font-weight:600;color:var(--ink)}

.colophon{display:flex;flex-wrap:wrap;justify-content:space-between;gap:8px 22px;margin-top:44px;padding-top:16px;
  border-top:1px solid var(--line);font-size:.72rem;line-height:1.75;letter-spacing:.03em;color:var(--muted)}
.colophon p{margin:0}
.colophon .sig{font-family:Georgia,serif;letter-spacing:.18em;color:var(--green)}

@media(max-width:560px){
  .cover-inner{padding:22px 18px 36px}
  figure.cover-photo img{object-position:24% 48%}
  .day-tabs{top:6px;margin-top:16px;padding:7px 8px;gap:4px}
  .day-tabs button{padding:5px 10px;font-size:.68rem}
  .day{scroll-margin-top:66px}
  .cover-title,.cover-sub{padding-right:0}
  .kicker{margin-top:36px;letter-spacing:.22em}
  .seal{display:none}
  .cover-meta{display:grid;grid-template-columns:1fr 1fr;gap:14px 18px}
  .page{padding:0 18px 44px}
  .intro-text{font-size:1.06rem;line-height:1.95}
  .glance{padding:16px 14px 4px}
  .glance-list a{grid-template-columns:30px 42px 1fr auto;gap:8px}
  .gi-num{font-size:1.3rem}
  .gi-title{font-size:.96rem}
  .day-head{padding-right:52px}
  .day-num{top:-6px;font-size:3.2rem}
  .stop,.hop{grid-template-columns:44px 14px 1fr;column-gap:7px}
  .rail::before,.hop-line::before{left:6px}
  .rail::after{left:1px}
  .stop-time{font-size:.92rem}
  .stop-body h3{font-size:1.08rem}
  .pb-hint{display:none}
  .plan-b .fold-pill{margin-left:auto}
  .note-grid{grid-template-columns:1fr;gap:10px}
  .colophon{display:block}
}

@media print{
  @page{size:A4;margin:9mm}
  html,body{background:#fff}
  body{font-size:9pt}
  .page{max-width:none;padding:0}
  .cover{-webkit-print-color-adjust:exact;print-color-adjust:exact}
  .cover-inner{max-width:none;padding:7mm 9mm 8mm}
  .intro{padding-top:3mm}
  .day{margin-top:4mm;padding-top:3mm}
  .day-head{break-inside:avoid;break-after:avoid}
  .eyebrow{break-after:avoid}
  .stop,.hop,.note,.day-foot,.glance,.colophon,.plan-b{break-inside:avoid}
  .hop{break-after:avoid}
  .day-foot{break-before:avoid}
  .fold-pill{display:none}
  .day-tabs{display:none}
  details.day[hidden]{display:block!important}
  figure.day-photo,figure.stop-photo{margin:3mm auto;break-inside:avoid}
  figure.day-photo figcaption,figure.stop-photo figcaption{padding-top:1mm;font-size:7.5pt}
  .notes{margin-top:6mm}
  .note{padding:10px 12px 8px}
  .note h3{margin-bottom:0}
  .colophon{margin-top:4mm;padding-top:8px}
  .notes{break-inside:auto}
  .note-grid{break-inside:auto}
  a{text-decoration:none;color:inherit}
}

@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>

<header class="cover">
{{COVER_PHOTO}}
  <div class="cover-inner">
    <div class="cover-top">
      <span class="brand">TOUR<b>·</b>PASS</span>
      <span class="edition">Travel Notes</span>
    </div>
    <p class="kicker">{{DESTINATION}}</p>
    <h1 class="cover-title">{{COVER_TITLE}}</h1>
    <p class="cover-sub">{{COVER_SUBTITLE}}</p>
    <dl class="cover-meta">
      <div><dt>日程</dt><dd>{{DATES}}</dd></div>
      <div><dt>时长</dt><dd>{{DURATION}}</dd></div>
      <div><dt>同行</dt><dd>{{PARTY}}</dd></div>
      <div><dt>节奏</dt><dd>{{PACE}}</dd></div>
    </dl>
    <span class="seal" aria-hidden="true">旅行</span>
  </div>
</header>

<main class="page">

  <section class="intro">
    <p class="eyebrow">写在出发前<span>PROLOGUE</span></p>
    <p class="intro-text">{{OVERVIEW}}</p>
  </section>

  <section class="glance">
    <p class="eyebrow">行程一览<span>AT A GLANCE</span></p>
    <ol class="glance-list">
{{DAY_INDEX}}
    </ol>
  </section>

  <nav class="day-tabs" aria-label="按天查看"></nav>

{{DAY_SECTIONS}}

  <section class="notes">
    <p class="eyebrow">行前小抄<span>BEFORE YOU GO</span></p>
    <div class="note-grid">
      <article class="note"><h3>预约与购票</h3><ul>{{NOTE_BOOKING}}</ul></article>
      <article class="note"><h3>怎么走</h3><ul>{{NOTE_TRANSIT}}</ul></article>
      <article class="note"><h3>花费参考</h3><ul>{{NOTE_COST}}</ul></article>
      <article class="note"><h3>随身与提醒</h3><ul>{{NOTE_TIPS}}</ul></article>
    </div>
  </section>

  <footer class="colophon">
    <p class="sig">TOUR PASS · 把行程排成一页风景</p>
    <p>行程时间为规划参考；开放时间、票价与预约规则请以官方渠道和现场为准。本页由 AI 按 Tour Pass 模板填写，不含实时核验。</p>
  </footer>

</main>
<script>
addEventListener("beforeprint",function(){
  document.querySelectorAll("details").forEach(function(d){d.open=true});
  document.querySelectorAll("details.day[hidden]").forEach(function(d){d.hidden=false});
  document.querySelectorAll(".day-tabs button").forEach(function(b){b.setAttribute("aria-pressed",b.textContent==="全部"?"true":"false")});
});
document.addEventListener("error",function(e){var t=e.target;if(t&&t.tagName==="IMG"){var f=t.closest("figure");if(f)f.remove()}},true);
(function(){
  var days=Array.prototype.slice.call(document.querySelectorAll("details.day"));
  var nav=document.querySelector(".day-tabs");
  if(!nav||!days.length)return;
  function setDay(index){
    days.forEach(function(d,i){d.hidden=index>=0&&i!==index});
    Array.prototype.forEach.call(nav.children,function(b,i){b.setAttribute("aria-pressed",String(i-1===index))});
    if(index>=0)days[index].scrollIntoView();
  }
  var all=document.createElement("button");
  all.type="button";all.textContent="全部";all.setAttribute("aria-pressed","true");
  all.addEventListener("click",function(){setDay(-1)});
  nav.appendChild(all);
  days.forEach(function(d,i){
    var num=d.querySelector(".day-num");
    var b=document.createElement("button");
    b.type="button";b.textContent="DAY "+((num&&num.textContent.trim())||("0"+(i+1)).slice(-2));
    b.setAttribute("aria-pressed","false");
    b.addEventListener("click",function(){setDay(i)});
    nav.appendChild(b);
  });
})();
</script>
</body>
</html>
```

---

**再提醒一次**：交付一个可下载的 `.html` 文件；不要留下占位符，不要改动样式。
