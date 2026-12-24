# 图形界面设计调研：GitHub 上的俄罗斯方块案例

调研日期：2026-12-24。Star 数取当日 GitHub 仓库搜索（`tetris in:name` 等查询）的结果，会随时间变化。

目标不是照搬某个项目，而是弄清“好看的俄罗斯方块”到底由哪些具体选择构成，再用 Blood 的 `pkg/ui`（Win32 + Direct3D 12 + DirectWrite）和已有规则层重新实现。下面 4 个仓库都做了浅克隆并读了关键源码 / 样式，其中 threejs 版本直接查看了仓库里的 `public/Demo.png`。所有图形均由本项目的 `gui/art.blood` 程序化绘制，没有拷贝任何仓库的源代码或美术资源。

## 1. chvin/react-tetris — 8,732 stars

<https://github.com/chvin/react-tetris> · 在线试玩：<https://chvin.github.io/react-tetris/?lan=zh>

React + Redux + Immutable 实现的经典案例，也是搜索里星数最高的专门俄罗斯方块项目。

- **视觉**：整台游戏是一台 Game Boy：外壳 `#efcc19`，LCD 屏 `#9ead86`，浅色方块 `#879372`，深色 / 鬼影 `#560000`、`#000`（见 `src/containers/index.less`）。所有图形靠 CSS + 一张精灵图完成，没有额外图片资源。
- **动效**：`src/components/matrix/index.js` 在检测到满行后把满行临时替换成 `animateColor` 做闪烁，再消行；这就是很值得借鉴的“消行闪白”节奏。
- **体验**：README 明确列出 localStorage 状态持久化（断电 / 刷新可续玩）、PC 键盘和移动端触控两套输入、按平台切换按键提示；`src/control/todo` 对左 / 右 / 下 / 旋转 / 硬降分别实现长按连发和延迟。
- **声音**：Web Audio 播放按键和消行音效。

**借鉴**：消行闪烁与“+分数”正反馈、最高分 / 状态持久化、左侧关键数据 + 右侧预览的阅读顺序。
**没有照搬**：没有做黄色 Game Boy 外壳；怀旧像素风辨识度高，但本次想要更现代、更通透的桌面观感，因此把复古的“厚实按键感”转译成霓虹渐变按钮和果冻质感方块。

## 2. Binaryify/vue-tetris — 2,767 stars

<https://github.com/Binaryify/vue-tetris> · 在线试玩：<https://binaryify.github.io/vue-tetris/>

React 版思路的 Vue / Vuex 移植，README 对交互细节写得更细。

- **输入**：按方向键的事件频率做限速，而不是跟着浏览器原生重复频率走；左右移动在贴墙时缩短延迟；触控 `touchstart` 和鼠标 `mousedown` 去重。
- **暂停 / 恢复**：监听 `visibilitychange`，切标签或来电时暂停并保存焦点状态，回来后继续；任何时刻刷新都能恢复。
- **音频**：只保留一个 mp3，用 Web Audio API 即时变调、叠加按键音和消行音。
- **规则差异**：计分 100 / 300 / 700 / 1500，每 20 行升一级（见 README 的 Rules 一节）。

**借鉴**：输入手感与“失去焦点不应偷偷掉块”的意识；桌面按钮同时响应鼠标点击和键盘等价键（如“开始游戏 · Enter”“暂停 · P”）。
**没有照搬**：本项目规则层仍是现代标准 100 / 300 / 500 / 800 × 等级、每 10 行升级、SRS 踢墙与 7-bag；GUI 版没有加入 Web Audio。

## 3. jakesgordon/javascript-tetris — 748 stars

<https://github.com/jakesgordon/javascript-tetris> · 试玩：<https://jakesgordon.com/games/tetris/>

单文件 `index.html` 的 HTML5 Canvas 实现，代码短、结构清楚。

- 纯 2D Canvas 绘制，没有前端框架；用 CSS 媒体查询在 10px–40px 之间切换整块尺寸（750px 宽封顶）。
- 带 next / hold 预览、落点鬼影、SRS 风格的旋转与踢墙测试（README 的 FUTURE 里明确列出 menu、animation、high scores 等未做项）。
- 方块用描边 + 颜色 + 简单高光绘制，不依赖复杂贴图。

**借鉴**：用少量 Canvas 原语画出有体积感的方块与鬼影；把 next / hold / 分数拆成独立信息区；2D 下棋盘的“一眼可读”优先于 3D 炫技。
**改进**：`javascript-tetris` 的 README 把动画、音效、最高分列为未来计划；本次 GUI 一开始就把计分动画、最高分持久化、中文界面和鼠标按钮做进去。

## 4. RylanBot/threejs-tetris-react — 558 stars

<https://github.com/RylanBot/threejs-tetris-react> · 在线试玩：<https://threejs-tetris-react.rylan.cn/>

Three.js + React 的 3D 俄罗斯方块，仓库自带 `public/Demo.png` 截图。

- **配色**：深灰蓝背景上放一组低饱和粉彩方块（粉、青、蓝、紫、绿、黄、橙），没有纯黑纯白的高对比硬边。
- **HUD**：右侧是悬浮式深色半透明卡片——Score / High 合在一张卡里，下面是 Next 卡，再下面是 Controls 卡，用圆角小胶囊装键位（Q、E、R、Space、Mouse）。
- **状态**：Game Over 用居中浅色圆角卡片盖在棋盘上，标题是粗体等宽感的英文；顶部标题与 GitHub 图标排成一条干净的横栏。
- **三维相机**：可拖拽旋转的 3D 井，方块是带描边的立方体。

**借鉴**：这是最终视觉方向的主要来源——深色夜景 + 粉彩霓虹方块 + 圆角玻璃卡片 + 胶囊键位 + 居中遮罩卡片。键位提示从“一行小字”改成“键帽 + 动作”的网格。
**没有照搬**：3D 立方体旋转虽然惊艳，但会牺牲落点判断；本项目保留 2D 俯视棋盘，把资源投入到方块光泽、鬼影、消行闪光和粒子反馈上。

## 另外两个检索到但未深入采用的方向

- `trungvose/angular-tetris`（538 stars）：Angular 版，在线演示是彩色方块 + 侧栏卡片，可作为同类现代 Web HUD 的佐证。
- `samtay/tetris`（1,034 stars，Haskell 终端版）与 `andrewrk/tetris`（494 stars，Zig）：说明终端和系统语言实现也有受众，但本次目标是桌面图形界面，所以只把终端版保留为 `tetris-cli` 后备。

## 落到 BLOOD TETRIS 图形版的设计决定

| 维度 | 决定 | 来源 |
|---|---|---|
| 主题 | 「午夜霓虹」：`#060a17 → #0e1328` 纵向渐变 + 青色 / 紫色呼吸光晕 + 漂浮星点 | threejs 的深色背景 + 粉彩，react-tetris 的“有性格的配色” |
| 标题 | 左侧 2×2 果冻块徽标，`BLOOD` 珊瑚红 + `TETRIS` 青色 + 「俄罗斯方块」；副标「经典 7-BAG · SRS 旋转踢墙 · 霓虹街机」 | threejs 的顶部品牌栏、react-tetris 的厚实标题 |
| 布局 | 三栏：左 220pt（暂存 / 本局数据 / 操作指南），中 330pt 棋盘卡，右 240pt（接下来 / 游戏按钮 / 小贴士），整体居中 | threejs 的悬浮 HUD 卡、javascript-tetris 的菜单分区 |
| 方块 | 26×26 圆角留缝果冻块：左上高光、右下暗边、四角渐变；活动块带外发光；鬼影为 15% 填充 + 64% 描边 | javascript-tetris 的描边+高光、threejs 的粉彩 |
| 数据 | 得分大号数字 + 千分位；最高分金色；等级胶囊；进度条（消行数 % 10）；「再消 N 行升级」 | react-tetris 的 Score/High/Lines/Level 结构，vue-tetris 的进度反馈 |
| 操作 | 底部键帽网格 8 项 + 鼠标可点的渐变主按钮 / 次按钮 / 退出按钮；键位同时绑定 Enter、方向键、WASD、X、Z、C、P、R、Esc | vue-tetris 的输入与按钮去重、threejs 的键位胶囊 |
| 动效 | 60 Hz Tick；消行 460 ms 暖白横带 + 500 ms 金 / 青 / 粉粒子；顶部「本次 +N」「升级！等级 N」浮层；按钮渐变与卡片阴影 | react-tetris 的消行闪烁、threejs 的卡片层次 |
| 状态 | 「准备开始」「已暂停」「游戏结束」三张居中毛玻璃遮罩卡；结束页显示新纪录徽章、本局得分、消行与等级 | threejs 的居中 Game Over 卡、react-tetris 的暂停层 |
| 持久化 | 最高分沿用 `tetris-best.txt`；700 ms 节流写盘，结束 / 暂停 / 重开 / 退出 / Tick 补写 | react-tetris / vue-tetris 的状态持久化 |

## 实现约束与取舍

- 只用 Blood 0.0.22 的 `pkg/ui`，未引入图片、字体或 JS 运行时；全部界面在 1040×740 逻辑点的原生窗口中由 GPU 渲染。
- 棋盘拆成 4 个 300×150 的 Canvas 带（每带 5 行）+ 1 个 300×600 的活动块 / 特效 Canvas。`pkg/ui` 每个 Canvas 上限 128 个三角形、256 条描边：静态堆叠每带最多 50 块 × 2 三角形 = 100，加 17 条网格线、每块 4 条高光 / 暗边，仍在预算内；活动块、鬼影、消行带与粒子集中在特效 Canvas 里，约 88 个三角形。实测没有丢块或溢出。
- 「消行闪带」覆盖的是本局最后消除的行位置（`Game.last_clear_rows` 位掩码）；行被压缩后原位置已空，所以视觉上是“原来那几行在发光碎裂”，与方块下落的紧凑感不冲突。
- Game Over 后故意不绑定 `Space` 重开，避免按住硬降键的玩家在没看清结算前就跳过结算页；重开只认 `Enter` 或按钮。
- 终端版保留全部原有行为和测试；GUI 与 CLI 共用 `game.blood`、`input.blood`、`highscore.blood`，规则只有一个来源。
