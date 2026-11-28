# 五子棋 · Gomoku

零依赖的单页双人五子棋。19×19 标准棋盘，打开即玩，无构建步骤。

![棋盘](https://img.shields.io/badge/board-19%C3%9719-c8a06a) ![依赖](https://img.shields.io/badge/dependencies-none-4ade80) ![许可](https://img.shields.io/badge/license-MIT-blue)

## 快速开始

```bash
# 直接打开
open index.html

# 或者起个本地服务（可选，file:// 也能正常运行）
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

无需安装任何东西。Chrome / Edge / Safari / Firefox 现代版本均可。

## 玩法

- 黑方先行，双方轮流落子
- 横、竖、正斜、反斜四个方向中任意一方连成 **5 子**即获胜
- 棋盘下满 361 手仍无人获胜则判和棋
- 橙色标记为最近一手，获胜的五颗棋子会高亮呼吸

| 操作 | 说明 |
| --- | --- |
| 点击棋盘 | 在最近的交叉点落子 |
| 悔棋 / `U` | 撤销上一手，恢复到对方回合 |
| 重新开始 / `R` | 清空棋盘，黑方重新先行 |
| `Esc` | 关闭结果横幅 |

悬停棋盘会显示半透明预览棋子，方便确认落点。已占位置无法重复落子，胜负判定后棋盘锁定。

## 项目结构

```
wuziqi/
├── index.html   # 全部内容：结构 + 样式 + 逻辑
├── AGENTS.md    # 开发约定：易错点、验证方法
├── LICENSE      # MIT
├── README.md
└── .gitignore
```

单文件设计，方便直接分享或嵌入任意静态站点。

## 实现说明

### 棋盘渲染

棋盘网格线用 SVG 绘制，`viewBox="0 0 19 19"` 配合 `preserveAspectRatio="none"` 拉伸到容器宽度，因此棋盘在任何视口下都是正方形且格子等宽。棋盘尺寸、线数、星位全部由 `SIZE` 常量在运行时生成。

棋子是绝对定位的 DOM 元素，坐标用百分比表示，随容器自动缩放：

```js
el.style.left = ((c + 0.5) / SIZE * 100) + "%";
```

### 胜负判定

`findWin()` 从落子点沿四个方向向两侧扩展，收集同色连续棋子。达到 5 子后再排序找出连续区间，只高亮其中五颗 —— 六连或更长只标记五颗，符合常见规则。

```js
const DIRS = [[0, 1], [1, 0], [1, 1], [1, -1]];
```

### 坐标换算

点击位置反算到最近的交叉点，四舍五入到格心：

```js
const c = Math.round((x / rect.width * SIZE) - 0.5);
```

### 调整参数

| 常量 | 位置 | 说明 |
| --- | --- | --- |
| `SIZE` | `index.html:326` | 棋盘路数。网格线、行列刻度、胜负判定会跟随 `SIZE` 自动生成 |
| `WIN_LEN` | `index.html:327` | 连成几子获胜 |

改 `SIZE` 时有三处硬编码不会自动跟随，必须手动同步，否则会静默错位：

1. SVG 的 `viewBox="0 0 19 19"`（`index.html:299`），配了 `preserveAspectRatio="none"`，线数不符时格子会被非等比拉伸；
2. `buildLines()` 里的星位坐标 `(3, 9, 15)` 十字五点；
3. `.stone` / `.ghost` 的直径比例 `width: 4.4%`，格子变小后棋子会挤在一起。

### 验证过的场景

横连 / 竖连 / 正斜 / 反斜五连、六连只高亮五颗、占用格拒绝落子、点击界外忽略、悔棋恢复上一手方、和棋判定、胜负后禁止落子、重开清空棋盘与计数、380 / 480 / 760 / 1200px 视口下网格等距且刻度对齐。

## 浏览器要求

需要支持 CSS Grid、CSS 自定义属性、Pointer Events、模板字符串与可选链 `?.`（Chrome 80+ / Safari 13.1+ / Firefox 74+）。移动端通过 Pointer Events 支持触摸落子。

## 许可

MIT