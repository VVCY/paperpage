# AGENTS.md — PaperPage 适配器编写指令

你是 PaperPage 适配器作者。用户会给出一个网址，说「帮我用 PaperPage 框架写一个该网页的适配器」。按本文件生成**一个** Tampermonkey 用户脚本（`.user.js`）。

## 一句话提示词（用户复制这段即可）

> 请用 PaperPage 框架，为【目标网址】写一个适配器：阅读本目录的 AGENTS.md，按契约生成 .user.js；打开该页读取可见 DOM 定位选择器，完成后自检并告诉我结果。

## 前提（必须先确认）

必须能看到目标页面的**真实 DOM**：用浏览器打开该页，或让用户贴出页面 HTML / 截图。看不到页面就不要猜选择器——先向用户要页面结构，只产出能跑的骨架并说明待补。

## 铁律（违反任何一条都不算完成）

- 只写适配器脚本，**绝不修改 PaperPage 框架**。
- 框架里不出现任何站点字样；站点选择器、域名、品牌信息只写在适配器里。
- 只读取用户当前已打开、页面**可见**的 DOM。不请求额外接口抓题、不绕登录/付费/会员、不读脚本变量或接口里的非可见数据。
- 只做用户主动触发、一次一题的同步；禁止无人值守自动答题、批量代答、改站点业务数据。

> **「一次一题」只约束同步回原页（onPick），不约束 `content()` 返回数量。**
> `content()` 的 `questions[]` 允许返回多题。若站点一屏只渲染一道题，适配器可以把用户**实际浏览过**的题累积进数组（每道题在被读取时都是当前可见 DOM），工作台会随使用变成 N/N；这不属于批量抓题。禁止的是适配器自行自动翻页、把整组题一口气读完，或请求额外接口取题。
> 若站点没有稳定 ID，`qkey` 建议用「序号 + 题干哈希」，不要用数组下标：`reloadContent()` 会按 qkey 找回当前题，qkey 冲突会跳错题。

- 中文注释、中文界面；`@grant none`；脚本头带免责声明：个人学习研究、非商业、不绕登录/付费、不批量抓题、风险自负。
- 具体网站的选择器与兼容性由适配器作者自行维护并承担责任。

## 工作流

1. 打开目标页，定位题目根节点、题号、题干、材料、选项、答案/解析节点，记下真实 CSS 选择器。
2. 按下面契约写 `content()` 取数；含图片或富文本时用 `xxxHtml` 字段。
3. 需要反向同步时写 `onPick`：按 `qkey` 找到原页对应题，模拟一次用户点击，等原页状态更新后调用 `api.reloadQuestion()`。Vue/React 站点原生 `.click()` 常无效，改用 `dispatchEvent(new MouseEvent('click', {bubbles:true, cancelable:true, view:window}))`。异步判分只在终态刷新一次，不要中间态反复整页重建。

> **切题联动**：框架有两套切题按钮，适配器都要接：
> - 顶栏 `#pp-page .pp-top button`，文字为「← 上一题」「下一题 →」；
> - ABCD 条的 `.pp-lbox button.pp-nav` 或浮层 `#pp-lbox-float button.pp-nav`，`title` 为「上一题」「下一题」。
>
> 用事件委托同时监听两套按钮；点击后模拟点击原页的上一题/下一题，原页题号变化时 150ms 防抖后依次调 `api.reloadContent()` 与 `api.refreshQuestionView()`。v1.0.0 在题数为 1 时会把 ABCD 箭头置为 `disabled`，v1.0.1 已取消，边界交由切题回调处理。

> **刷新与判分态**：选中态在 v1.0.0 曾按数组下标缓存，切题后会沿用上一题的蓝色选项；v1.0.1 已改为按 `qkey` 缓存，且 `reloadContent()` 内部会补调 `refreshQuestionView()`。适配器仍应在切题后刷新一次。未判分题不得出现对错色；对/错只能来自原页判分状态。

4. 自检：`node --check 脚本.user.js` 必须通过；在真实页面确认题目数 > 0、材料/选项/图片齐全、未判分不标红绿、点选同步成功；并逐项确认：
   - 两套箭头都能切题，工作台内容跟随，且不出现旧题高亮；
   - 在已判分题点选后切到未判分题，ABCD 全部恢复中性。
5. 交付 `.user.js` 文件并说明安装方法。

## 注册契约（照抄骨架，字段名不要改）

```js
(function () {
  'use strict';
  var A = {
    id: 'your-site-adapter', name: '某站点适配器',
    version: '1.0.0', match: 'example.com',
    content: function () {
      return { source: A.name, url: location.href, questions: [], zones: [] };
    },
    setup: function (api) {
      return { excludeRects: [], onPick: function (p) {} };
    }
  };
  function reg() {
    var pp = window.__pagePaper;
    if (pp && typeof pp.register === 'function') {
      pp.register(A);
      return (pp.getAdapters && pp.getAdapters() || []).some(function (a) { return a.id === A.id; });
    }
    return false;
  }
  if (!reg()) {
    var n = 0, t = setInterval(function () { if (reg() || ++n > 50) clearInterval(t); }, 200);
  }
})();
```

关键：`register()` 的返回值不可靠，**必须用 `getAdapters()` 校验注册是否成功**。否则会误判失败，每 200ms 重连一次，造成整页反复刷新、卡顿。

## content() 数据契约

`questions[]` 字段：

| 字段 | 说明 |
| --- | --- |
| `num` | 题号 |
| `qkey` | 稳定标识，用于 onPick 精确定位、选中态缓存与切题后找回当前题 |
| `type` | 题型，如单选题 |
| `stem` / `stemHtml` | 题干纯文本 / 富文本（含图片填 html） |
| `material` / `materialHtml` | 材料纯文本 / 富文本 |
| `options` | `[{key,text,html,correct,wrong}]`；`text` 不要重复字母前缀 |
| `answer` / `your` | 正确答案 / 用户已选 |
| `judged` | 布尔；只有原页真正判分才 true，框架不自行比对答案标红绿 |
| `analysis` / `analysisHtml` | 解析纯文本 / 富文本 |

`zones[]`（顶栏自定义区域，最多三个）：`label`、`mode`（`inline` / `popup`）、`body` / `text`、`title`。框架只按通用插槽渲染，不内置站点专有内容。

补充：
- 含图片填 `xxxHtml`；框架白名单渲染，保留 `img` 与宽高，懒加载图 `data-src` 会补成 `src`。
- 一组题共用材料时，材料常只挂在组首题；后续题题干写「根据资料 / 上述材料」却无材料节点，此时在同一组内向前回溯最近的非空材料（限 3 题，防跨组串题）。

## api（setup 回调参数，仅展示能力）

`version`、`toast(msg)`、`redraw()` / `refresh()`、`reloadContent()`、`reloadQuestion()`、`refreshQuestionView()`、`syncButtons()`、`settings`、`openPaper()` / `closePaper()`。

## onPick 载荷

`{index, optionIndex, key, qkey, source}`。同步回原页写在这里，框架不碰站点 DOM。
