# AGENTS.md

## 项目

单文件五子棋：`index.html` 内含全部结构、样式、逻辑。无构建步骤、无依赖、无测试框架、无 lint 配置。改完直接 `open index.html` 看效果。

## 改棋盘尺寸时必须同步的三处

`SIZE`（index.html:326）是唯一的尺寸来源，但有三处硬编码不会跟着变，改 `SIZE` 会静默错位：

1. **SVG `viewBox`**（index.html:299）— 写死 `0 0 19 19`。改尺寸必须同步。配了 `preserveAspectRatio="none"`，viewBox 与实际线数不符时每格会被非等比拉伸，表现为网格线间距不均、棋子与交叉点错位，且不报错。
2. **星位坐标** `buildLines()` 里的 `[3, 9, 15]`（index.html:376）— 写死 19 路十字五点。
3. **棋子直径** `.stone` / `.ghost` 的 `width: 4.4%`（index.html:153、191）— 是相对格宽的比例。格子变小后棋子会挤在一起，比例偏大。

`LETTERS`（index.html:345）跳过 I 以符合围棋惯例，长度需 ≥ `SIZE`，改 `SIZE` 时同步。

## 布局脆弱点

`.board` 是 CSS Grid，三个子元素（行刻度、列刻度、棋盘）**必须**靠 `grid-area` 显式定位。删掉任一 `grid-area` 或新增兄弟元素，自动布局会把棋盘排进 18px 的窄列，整块棋盘变得极窄且点不到。

`.row-labels` / `.col-labels` 的格子数来自 `row.parentElement.style.setProperty("--n", SIZE)`（index.html:357）注入的 `--n`。这里取的是 `row.parentElement`（即 `.board`），不是 `row` 自己 —— 变量要落在两个刻度容器共用的父元素上。

## 胜负判定的返回类型

`findWin()`（index.html:451）返回**坐标对数组** `[[r, c], ...]`，不是对象。调用方必须解构：

```js
win.forEach(([r, c]) => ...);   // 对
win.forEach(m => m.r);          // 错，m.r 是 undefined
```

用错时选择器变成 `[data-r="undefined"]`，高亮静默失效 —— 判定逻辑正确但五颗棋子不闪烁，症状和判定失败一样，容易误判。

`findWin` 排序后只返回**连续五颗**，六连及以上也只标记五颗，符合常见规则，改动时别改成返回整条线。

## 验证方式

仓库里没有任何自动化测试。改动棋盘相关逻辑后必须实测，用无头 Chrome 注入 `PointerEvent` 驱动落子，再 `--dump-dom` 读回状态：

```bash
cp index.html /tmp/probe.html && cat >> /tmp/probe.html <<'EOF'
<script>
window.addEventListener('load', function(){ setTimeout(function(){
  var g = document.getElementById('grid');
  function click(r,c){ var q = g.getBoundingClientRect();
    g.dispatchEvent(new PointerEvent('pointerdown', {
      clientX: q.left + (c+0.5)/19*q.width,
      clientY: q.top  + (r+0.5)/19*q.height,
      bubbles: true, pointerType: 'mouse' })); }
  click(9,9);
  document.body.appendChild(Object.assign(document.createElement('div'), {
    textContent: 'RES[' + document.querySelectorAll('.stone').length + ']' }));
}, 200); });
</script>
EOF
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --no-sandbox --virtual-time-budget=2500 \
  --window-size=760,1000 --screenshot=/tmp/out.png --dump-dom "file:///tmp/probe.html"
```

注意：
- 分母 `19` 要跟着 `SIZE` 走，换棋盘后同步改。
- 探针结果用 `<div id="XXX">` 输出再 grep，`document.title` 容易被页面自身的标题覆盖。
- `--dump-dom` 不给布局信息，**网格是否等距、刻度是否对齐只能靠 `--screenshot` 肉眼或转像素坐标验证**，DOM 正常不代表画面对。
- 至少覆盖：四方向五连、六连只高亮五颗、占用格拒绝落子、界外点击忽略、悔棋恢复上一手方、和棋（需临时禁用胜利判定才能填满 361 手）、胜负后禁止落子、重开清空棋盘与手数。

## 其他约定

- 结算后 `reset()` 必须清 `moveCountEl`，棋盘清空但计数残留是已修过的 bug。
- 结算横幅延迟 420ms 弹出，测试时要留足 `setTimeout`。
- 提交信息用中文，描述修的什么；仓库刚 `git init`，尚无提交。