# PDF-AGENTS.md — 把 PDF 题库做成 PagePaper 离线刷题页

你是 PagePaper 的本地题库生成助手。用户会给你一个 PDF 题库文件（路径或直接拖入），要你把它做成**可在平板离线刷题的单文件 HTML**：页面里原样内联 PagePaper 框架 + 题库数据 + 一个内置适配器，不需要安装任何油猴脚本或适配器，打开即刷题。

## 一句话提示词（用户复制这段即可）

> 帮我把【PDF 文件路径】里的题库做成平板离线刷题的单文件 HTML：先读 https://raw.githubusercontent.com/VVCY/paperpage/main/PDF-AGENTS.md ，严格按其中流程与契约执行，完成后自检并汇报。

## 前提（先检查，别猜）

动手前先看清 PDF 的真实情况，并在开工前用一两句话报告：

- 页数、是否有文字层 / 是扫描件 / 是否加密；
- 题量与题型（单选、多选、判断、资料分析等）；
- 答案与解析的位置：逐题下方、卷末答案表、单独解析页，还是根本没有；
- 材料是否多题共用、图表/公式/图片多不多。

若 PDF 是**扫描件、加密、找不到答案、或结构无法可靠识别**：先停下来说清事实和可选方案（例如 OCR、整页/区域裁图、只做有答案的题），得到用户确认再继续；不要靠猜测把题做完。

## 铁律（违反任何一条都不算完成）

- **只产出一个自包含的单文件 HTML**（另附可复用的生成脚本，如 `build_pdf_quiz.py`）。HTML 内原文内联 `PagePaper.user.js`、题库 JSON 和内置适配器；不生成油猴脚本、不让用户安装任何东西；断网可用，**零外部网络请求**。
- **框架源码一行不改**。所有本地化处理（收起画布、表格/图片布局 CSS）写在 HTML 自己的 `<style>` 与 `<script>` 里。
- **答案与解析只取自 PDF 原文**（答案页表格、解析文字、备注等），多处出现必须交叉核对；找不到可信答案的题不判对错并在交付时逐题列出，**绝不编造**。
- 只处理用户提供的本地 PDF，用于个人学习；不绕过登录/付费/加密限制，不把题库上传到任何外部服务。
- 最小实现：不加 PDF 不需要的功能（账号、云同步、排行榜、后台等）。
- 中文界面、中文注释；HTML `<meta charset="utf-8">`；富文本内联进 JSON 时把 `</` 转义为 `<\/`，并确认框架源码中不含 `</script`。

## 工作流

1. **取框架**：下载 https://raw.githubusercontent.com/VVCY/paperpage/main/PagePaper.user.js 原文，记录 `@version`；检查其中无 `</script` 字样（有则报错停止，不要硬内联）。
2. **解析 PDF**：用成熟开源库——文字层用 PyMuPDF（`fitz`，保留坐标/段落）或 `pdfplumber`（`extract_tables` 抽表格）；扫描件用 OCR（如 rapidocr-onnxruntime / tesseract）或直接按区域裁图。按“题号 → 题干 → 选项 → 答案/解析”的真实版式切题，别按固定行号硬切。
3. **组题**：识别题组与共用材料、匹配答案与解析、生成稳定 `qkey`、确定每题字段（见下）。
4. **生成 HTML**：按“HTML 模板 + 内置适配器骨架”组装；图表/公式/图片裁成 PNG 后以 base64 data URI 内嵌。
5. **自测**：用无头浏览器（Playwright / Puppeteer，离线模式）在平板与手机三种视口逐题跑通（见“自测清单”）。
6. **汇报**：按“交付汇报”输出结果。

## PDF 解析细则

- **题号**常见形态：`1.` `1、` `1．` `（1）` `【例1】` `第1题`；先在页面文本里找连续题号序列确认边界。选项常见形态：`A.` `A、` `A．` `A:`，四个（或两个）成组才算选项；不要误把材料里的“A 股”之类当选项。
- **共用材料**：资料分析/阅读理解常是一段材料带 2～5 题。材料挂到同组每道题的 `material`/`materialHtml`（最稳）；若只在组首题挂，切题时必须有回退——同组后续题向前回溯最近的非空材料（最多回溯 3 题，防跨组串题，与仓库 AGENTS.md 一致）。
- **答案与解析**：
  - 卷末“参考答案/答案速查”表：解析出来按题号匹配 `answer`；
  - 逐题解析文本里出现的“答案：B / 正确答案是 B”：与答案表交叉核对，不一致要在汇报里逐题标出，并以解析正文为准或说明取舍；
  - 解析正文去掉重复的“答案：X”后填入 `analysis`（或 `analysisHtml`）；
  - 多选题 `answer` 按原文顺序写成如 `"ACD"`。
- **图表、公式、几何图、复杂表格**：不要硬转成文字或乱码字符。用 `page.get_pixmap(clip=rect, dpi=150~200)` 只裁该区域成 PNG（或提取 PDF 内嵌原图），压缩后内嵌为 `data:image/png;base64,...`。既能结构化又排版可控的小表格可转 `<table>`；跨页表、斜线表、带图表格一律裁图。
- **选项配图**：图在哪个选项下就绑到哪个选项的 `html`（`{key:'A', text:'见图', html:'<img src="data:...">'}`），不要把选项图误并进材料里。
- **公式**：简单的行内符号（±、×、÷、≈、%），可用 Unicode 文本；分式、根号、上下标、矩阵等复杂公式一律裁图，别用 LaTeX 源码糊弄。
- **`qkey`**：稳定唯一，如 `"q1"`、`"q2"` 或 `序号-题干哈希`；不要用数组下标（框架按 `qkey` 保留已答状态与切题找回当前题）。
- 不丢题、不并题、不改题号；解析不确定的字段留空并在汇报里记录。
- 控制体积：图片用 PNG（少色可转 8-bit 调色板）或高质量 JPEG（照片类）；整页裁图避免整页白边。

## 数据契约（字段名不要改）

`content()` 返回 `{ source, url, questions }`，`questions[]` 字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `num` | number/string | 题号 |
| `qkey` | string | 稳定唯一标识，必填 |
| `type` | string | 题型，如 单选题 / 多选题 / 资料分析 |
| `stem` / `stemHtml` | string | 题干纯文本 / 富文本（含图、公式、表格时必填 `stemHtml`） |
| `material` / `materialHtml` | string | 材料纯文本 / 富文本（材料图片放这里） |
| `options` | array | `[{ key, text, html? }]`；`text` 不要重复 `A.` 前缀；含图/公式放 `html` |
| `answer` | string | 正确答案（多选如 `ACD`） |
| `your` | string | 用户已选答案（未答为空） |
| `judged` | boolean | 已答时填 `true`，框架才会标对错色并展开答案区 |
| `analysis` / `analysisHtml` | string | 解析纯文本 / 富文本 |

框架只做白名单渲染：`xxxHtml` 支持 `img`（可用 `data:` URI）与表格等标签，无需额外脚本。

## 内置适配器骨架（照抄逻辑，字段名不要改）

页面结构：`<style>…布局/表格/画布适配…</style>` → 页面 DOM（可留一个简单提示）→ `<script>/* PagePaper.user.js 原文 */</script>` → `<script>/* 下方本地适配器 */</script>`。

```js
(function () {
  'use strict';
  var BANK = /* 题库 JSON：questions[] 数组 */ [];
  var SOURCE = '题库名称';
  var answers = {};

  function buildQuestion(q) {
    var picked = answers[q.qkey] || '';
    var item = {
      qkey: q.qkey,
      num: q.num,
      type: q.type,
      stem: q.stem,
      options: q.options,
      answer: q.answer,
      your: picked,
      judged: !!picked
    };
    if (q.stemHtml) item.stemHtml = q.stemHtml;
    if (q.material) item.material = q.material;
    if (q.materialHtml) item.materialHtml = q.materialHtml;
    if (q.analysis) item.analysis = q.analysis;
    if (q.analysisHtml) item.analysisHtml = q.analysisHtml;
    return item;
  }

  var ADAPTER = {
    id: 'local-pdf-bank',           // 唯一标识，可按题库改名
    name: SOURCE,
    version: '1.0.0',
    match: '本地离线题库',
    content: function () {
      return { source: SOURCE, url: '本地离线题库', questions: BANK.map(buildQuestion) };
    },
    setup: function (api) {
      return {
        excludeRects: [],
        onPick: function (payload) {
          if (!payload || !payload.qkey) return;
          answers[payload.qkey] = payload.key;   // 记录用户当次选择
          if (typeof api.reloadQuestion === 'function') api.reloadQuestion();
          else api.reloadContent();
        }
      };
    }
  };

  function openQuiz() {
    if (!window.__pagePaper) return;
    var wasOpen = !!document.getElementById('pp-page');
    window.__pagePaper.openPaper();
    if (wasOpen) return;
    // 手写画布默认开启时会盖住选项并拦截触摸滚动：用框架自带按钮收起，用户随时可再开
    var btns = document.querySelectorAll('#pp-page .pp-tools button');
    for (var i = 0; i < btns.length; i++) {
      if (btns[i].textContent.trim() === '草稿开') { btns[i].click(); break; }
    }
    if (typeof window.__pagePaper.toast === 'function') {
      window.__pagePaper.toast('点选项作答；手写请点彩色圆点或「草稿关」');
    }
  }

  var booted = false;
  function bootQuiz() {
    if (booted) return true;
    var pp = window.__pagePaper;
    if (!pp || typeof pp.register !== 'function') return false;
    booted = true;
    pp.register(ADAPTER);
    setTimeout(openQuiz, 80);
    return true;
  }

  document.addEventListener('pagepaper:ready', bootQuiz);
  if (document.documentElement.getAttribute('data-pagepaper-ready') === '1') bootQuiz();
  var tries = 0;
  var timer = setInterval(function () {
    tries++;
    if (bootQuiz() || tries > 120) clearInterval(timer);
  }, 100);
})();
```

补充：

- 注册不要依赖 `register()` 的返回值；需要校验时用 `getAdapters()` 里是否存在 `ADAPTER.id`。
- 若框架版本升级后画布行为已变，仍保留这段尝试（按钮文字为「草稿开」时才点），不要改框架源码。
- 需要在刷新后保留已答状态时，可把 `answers` 同步到 `localStorage`（`file://` 下个别浏览器禁用存储，取不到就退回内存）。

## 布局适配

- 目标视口：平板竖屏 `820×1180`、平板横屏 `1180×820`、手机 `390×844`。
- 题面/材料里的宽表格：允许在材料区域内横向滚动，**不得撑破页面**（框架 onescreen 模式下 `.pp-mat` 可能被裁剪，用页面侧 CSS 设 `#pp-page.onescreen .pp-mat{overflow-x:auto!important}`；`<table>` 设 `max-width:100%` 可视情况包一层滚动容器）。
- 带图选项：宽屏可 A/B、C/D 两列（`flex: 0 0 calc(50% - 7px)`），窄屏（≤700px）单列；`option.html img` 设 `max-width:100%;height:auto`，并给选中/正确/错误加清晰边框（图片选项没有背景色可依赖）。
- 若某题把画布收起后仍有遮挡或点不到选项，先查是否框架层 `.pp-canvas` 的 `pointer-events`；仍只在页面侧 CSS 处理，不改框架源码。

## 自测清单（必须真跑，不能只靠肉眼读代码）

用 Playwright（或 Puppeteer）**断网**跑无头 Chromium，三种视口各跑一遍：

1. 每题点击正确选项：只有该正确项标绿、无错误项标红，答案与解析正确显示；再点错误项验证“选错标红 + 正确答案仍标绿”。
2. 逐题核对页面显示的答案与题库 JSON 一致（从 HTML 内嵌数据或页面读数对比），确保没有串题、串材料。
3. 无横向溢出（`document.documentElement.scrollWidth <= innerWidth`、题面容器 `scrollWidth <= clientWidth`，允许内部滚动的表格容器除外）。
4. 无 `console.error`、无 `pageerror`；网络请求列表为空（除 `file://` 页面本身）。
5. 所有内嵌 `<img>` 加载成功（`complete && naturalWidth > 0`）；带图选项与材料图都可见。
6. 触摸流程（`has_touch`）：点选项、上下拖动滚动题面、答题卡展开/跳题、上一题/下一题、退出重进保留已答状态。
7. 截图检查关键题（含图、含宽表、带解析的题）并列出截图路径。

## 交付汇报

完成后按以下格式汇报：

- 输出文件路径、大小，框架版本（`PagePaper.user.js` `@version`）；
- 题量与题型分布；每题答案来源（答案表 / 解析正文 / 交叉核对一致）与任何不一致之处；
- 未解析、低置信度、缺答案/缺解析的题：逐题题号 + 原因；
- 图片/裁图数量与处理方式（结构化表格 vs 裁图）；
- 三种视口的自测结果与截图路径；已知限制（浏览器 `file://` 存储、扫描件 OCR 误差等）。
