# AGENTS.md

## 项目

单文件五子棋：`index.html` 内含全部结构、样式、逻辑。无构建步骤、无依赖、无测试框架、无 lint 配置。改完直接 `open index.html` 看效果。

## 改棋盘尺寸时必须同步的三处

`SIZE`（index.html:366）是唯一的尺寸来源，但有三处硬编码不会跟着变，改 `SIZE` 会静默错位：

1. **SVG `viewBox`**（index.html:332）— 写死 `0 0 19 19`。改尺寸必须同步。配了 `preserveAspectRatio="none"`，viewBox 与实际线数不符时每格会被非等比拉伸，表现为网格线间距不均、棋子与交叉点错位，且不报错。
2. **星位坐标** `buildLines()` 里的 `[3, 9, 15]`（index.html:424）— 写死 19 路十字五点。
3. **棋子直径** `.stone` / `.ghost` 的 `width: 4.4%`（index.html:154、192）— 是相对格宽的比例。格子变小后棋子会挤在一起，比例偏大。

`LETTERS`（index.html:392）跳过 I 以符合围棋惯例，长度需 ≥ `SIZE`，改 `SIZE` 时同步。

## 布局脆弱点

`.board` 是 CSS Grid，三个子元素（行刻度、列刻度、棋盘）**必须**靠 `grid-area` 显式定位。删掉任一 `grid-area` 或新增兄弟元素，自动布局会把棋盘排进 18px 的窄列，整块棋盘变得极窄且点不到。

`.row-labels` / `.col-labels` 的格子数来自 `row.parentElement.style.setProperty("--n", SIZE)`（index.html:405）注入的 `--n`。这里取的是 `row.parentElement`（即 `.board`），不是 `row` 自己 —— 变量要落在两个刻度容器共用的父元素上。

## 胜负判定与规则

判定入口是 `judge(r, c, p)`（index.html:534），返回对象：

```js
{ type: "win", stones: [[r, c], ...] }   // stones 仍是坐标对数组
{ type: "forbidden", reason: "三三" }     // reason 为 三三 / 四四 / 长连
{ type: "none" }
```

`stones` 必须解构，用错时选择器变成 `[data-r="undefined"]`，高亮静默失效：

```js
verdict.stones.forEach(([r, c]) => ...);   // 对
```

三档规则由 `rule` 变量控制，`RULES` 提供空闲态提示文案：

- `free` 无禁手：穿过落子点的 run ≥5 即胜，长连也算
- `standard` 六连不胜：run 恰好为 5 才胜，六连及以上不判胜；不能用「存在五连窗口」判定，否则六连会被误判
- `renju` 连珠：白方 run ≥5 胜；黑方恰好五连优先，否则长连、四四、三三禁手

禁手判定在 `place()` 里先 `board[r][c] = p` 模拟、调用 `judge` 后还原，再决定提交或拒绝；禁手路径不能留下 board / moves / DOM 残留。窗口分析用 `lineOf()` 取 ±4 格（`#` 墙 / `X` 己方 / `O` 对方 / `.` 空），`hasFour()` / `isOpenThree()` 只统计包含落子点（索引 4）的形状，避免把同一线上已有的棋形误算成新禁手。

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
- 至少覆盖：四方向五连、六连只高亮五颗、占用格拒绝落子、界外点击忽略、悔棋恢复上一手方、和棋（需临时禁用胜利判定才能填满 361 手）、胜负后禁止落子、重开清空棋盘与手数；三档规则切换清盘、连珠黑三三 / 四四 / 长连被拒且手数不变、黑五连优先、白长连获胜、六连不胜下长连不判胜。

## 其他约定

- 结算后 `reset()` 必须清 `moveCountEl`，棋盘清空但计数残留是已修过的 bug。
- 结算横幅延迟 420ms 弹出，测试时要留足 `setTimeout`。
- 提交信息用中文，描述改了什么；推送前先跑探针验证。