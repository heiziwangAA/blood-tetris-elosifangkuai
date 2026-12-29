# BLOOD TETRIS · 俄罗斯方块

> 一个用新编程语言 [Blood](https://github.com/anomalyco/blood) 写的俄罗斯方块小游戏。有漂亮的图形界面，也有复古的终端版，规则和手感都按现代俄罗斯方块的标准来：方块落地后还能滑一滑、长按能快速横移、T 旋和连消都有额外加分。想试试新语言能做什么，或者单纯想来一局，都欢迎。
>
> **备注：这是一款纯 3A 游戏——AI 查询、AI 编写、AI 发布，全程无人操作。作者本人是纯小白，完全不懂编程，只负责提想法和点确认。**

用 Blood 0.0.22 写的本地俄罗斯方块，现在有两套前端：

- **图形版（默认）**：`pkg/ui` 原生桌面窗口（Windows 上为 Win32 + Direct3D 12 + DirectWrite），全中文「午夜霓虹」界面、果冻质感方块、消行闪光粒子、60 Hz 动画和鼠标可点按钮。入口 `tetris.gui.main`。
- **终端版**：`pkg/terminal` 的 64×24 全中文 TUI，保留原样。入口 `tetris.main`。

两套前端共用同一份规则层和最高分文件 `tetris-best.txt`（写在运行目录，写不进去也不会影响游戏）。

## 运行

在项目目录里，或直接双击 `tetris.exe`：

```powershell
# 图形版（已构建好的可执行文件）
.\tetris.exe

# 终端版（已构建好的可执行文件，需要交互式终端）
.\tetris-cli.exe

# 用 Blood 重新构建 / 运行
$blood = "$env:LOCALAPPDATA\Programs\Blood\bin\blood.exe"
& $blood run                       # 按 package.blood 的 entry 启动图形版
& $blood run tetris.main           # 启动终端版
& $blood build tetris.gui.main -o tetris.exe
& $blood build tetris.main -o tetris-cli.exe
```

图形版窗口 1040×740 逻辑点，建议 1920×1080 或更大的桌面（本机 1600×900 下窗口 1056×779 像素可完整显示）。需要 D3D12；Windows 10/11 自带的微软雅黑 / DirectWrite 字体回退即可显示中文，不需要安装任何额外资源。

终端版窗口至少需要 64×24 字符；正常游玩 80×24 以上体验最好。终端版用 24-bit 真彩色渲染，`NO_COLOR` / `TERM=dumb` 不会把棋盘降成灰色。

## 图形版界面

- **顶部**：2×2 果冻块徽标、`BLOOD`（珊瑚红）+ `TETRIS`（青色）+「俄罗斯方块」、副标「经典 7-BAG · SRS 旋转踢墙 · 霓虹街机」，右侧是「经典模式」「SRS · 7-BAG」胶囊。
- **左栏**：「暂存」（空时提示「按 C 暂存」）、「本局数据」（大号得分 + 千分位、最高分、消行、等级胶囊、升级进度条与「再消 N 行升级」）、「操作指南」（键帽 + 动作网格）。
- **中栏**：4 条 5 行的棋盘带 + 活动块 / 鬼影 / 特效层。26×26 留缝果冻块带渐变高光与暗边，活动块带外发光，鬼影是半透明描边块；消行时有暖白横带、粒子、「本次 +N」金色浮层，升级时有「升级！等级 N」青色浮层。
- **右栏**：「接下来」5 个预览（第一个高亮）、「游戏」按钮组（主按钮带渐变，旁边有重开与退出），以及规则 / 分数小贴士。
- **遮罩卡**：「准备开始」「已暂停」「游戏结束（含新纪录徽章、本局得分、消行与等级）」三张居中卡片；卡片里和右栏的主按钮状态同步。
- **背景**：`#060a17 → #0e1328` 的午夜渐变、缓慢呼吸的青色 / 紫色光晕和 16 颗缓慢下落、闪烁的星点，全部用 Canvas 三角形绘制，无图片素材。

图形版所有按钮都可以鼠标点击；键盘快捷键和按钮等价。**Game Over 后故意不绑定空格重开**，避免按住硬降键的玩家没看清结算就跳过结算页；重开只认 `Enter` 或按钮。

## 操作

| 按键 | 动作 |
|---|---|
| `←` / `→`，`A` / `D` | 左右移动（按住自动横移，ARR 30 ms） |
| `↑` / `W` / `X` | 顺时针旋转 |
| `Z` | 逆时针旋转 |
| `↓` / `S` | 按住软降（20 倍重力，每格 +1 分） |
| `Space`（空格） | 硬降（每格 +2 分） |
| `C` | 暂存 / 交换暂存块（每个方块落地前一次） |
| `P` / `Esc` | 暂停 / 继续 |
| `Enter`（回车） | 开始；暂停时继续；游戏结束时重开 |
| `R` | 立即重开 |
| `Q` / `Ctrl+C` | 退出（终端版）；图形版点「退出游戏」或关闭窗口 |

准备界面还可以用空格开始；终端版失焦或窗口缩小到 64×24 以下会自动暂停；图形版在 Tick 间隔超过 1 秒（失焦/最小化）时自动暂停。方向键和 `WASD` 按物理键位识别（Kitty 键盘协议下 Dvorak 等布局也能用）；`X`、`Z`、`C`、`P`、`R`、`Q` 也接受字母本身。

## 规则

- 10×20 棋盘，7-bag 随机：每 7 个方块正好是 I、O、T、S、Z、J、L 各一个。
- 标准 SRS 旋转与踢墙，O 块旋转不位移。
- 有落点幽灵块、暂存槽（HOLD）和接下来 5 个预览块。
- 消行得分：1/2/3/4 行 = 100/300/500/800 × 当前等级；每消 10 行升一级。
- T-Spin（3 角判定，含 Mini）、Back-to-Back 连锁 1.5 倍、Combo 连击（每步 +50×等级）、全清奖励（按消行数 800/1200/1800/2000×等级）。
- 重力间隔：1 级 800 ms，每级快 70 ms，12 级起封顶 80 ms。按住软降以 20 倍重力下落（每格 +1 分），松开恢复。
- 锁延迟：方块落地后有 500 ms 才锁定，期间移动/旋转可重置计时（每块在同一最低行最多重置 15 次，落到更低行恢复次数）；软降到底不会瞬间锁定。
- 下一个方块在出生点被挡住时游戏结束；棋盘上方有 4 行隐藏缓冲，方块可部分锁在缓冲里，整块锁在可见区上方判负（lock-out）。
- 最高分按 700 ms 节流写入 `tetris-best.txt`，游戏结束 / 暂停 / 重开 / 退出时立即补写；图形版用鼠标关窗口也能保住已记录的分数（最多滞后一个节流窗口）。

## 设计调研

图形版不是凭感觉画的配色和布局。调研了 GitHub 上 4 个有代表性的俄罗斯方块项目，并把结论写进 [`docs/design-research.md`](docs/design-research.md)：

| 项目 | Stars（2026-12-24） | 主要参考点 |
|---|---|---|
| [chvin/react-tetris](https://github.com/chvin/react-tetris) | 8,732 | Game Boy 视觉语言、消行闪烁、本地状态持久化、键盘 / 触控双输入 |
| [Binaryify/vue-tetris](https://github.com/Binaryify/vue-tetris) | 2,767 | 输入连发调校、失焦 / 切页暂停、Web Audio 音效 |
| [jakesgordon/javascript-tetris](https://github.com/jakesgordon/javascript-tetris) | 748 | 纯 Canvas 绘制、next / hold / 鬼影、2D 可读性优先 |
| [RylanBot/threejs-tetris-react](https://github.com/RylanBot/threejs-tetris-react) | 558 | 深色 + 粉彩配色、悬浮 HUD 卡、键位胶囊、居中 Game Over 卡 |

最终落成「午夜霓虹」方向：深色背景 + 粉彩果冻块 + 圆角玻璃卡片 + 键帽提示 + 居中遮罩卡；没有照搬黄色 Game Boy 外壳或 3D 立方体井，也没有使用这些仓库的任何源代码或美术资源。

## 代码结构

| 文件 | 内容 |
|---|---|
| `game.blood` | 纯规则：棋盘、7-bag、方块定义、SRS 踢墙表、碰撞、消行、计分、暂存、幽灵块、暂停、消行行位掩码 `last_clear_rows`；文件末尾含 1 个 7-bag 内联测试 |
| `input.blood` | `terminal.Event` → `Command` 按键映射，以及 `apply_play` 分发（两套前端共用） |
| `highscore.blood` | 共用最高分读写 `load_best` / `save_best` |
| `render.blood` | 终端版渲染器：把 `Game` 画到 `terminal.Grid` 的中文彩色界面 |
| `main.blood` | 终端版事件循环：`terminal.Host` / `terminal.Screen`、重力计时、焦点 / 缩放自动暂停 |
| `gui/art.blood` | 图形版画师：调色板、果冻块、鬼影、棋盘带、消行闪光 / 粒子、预览、徽标、动态背景 |
| `gui/main.blood` | 图形版：`State` / `Msg`、纯 `update`、60 Hz `Tick` 调度、`pkg/ui` 布局与全部中文界面、`ui.run` 入口 |
| `game_tests.blood` | 42 个规则测试（加 `game.blood` 内联 1 个，规则层共 43 个）：锁延迟、软降、T-Spin/B2B/Combo/全清、缓冲行与 lock-out |
| `input_tests.blood` | 13 个输入 / 分发测试：方向键、WASD、Dvorak、Ctrl+C、松开事件、`apply_play`、软降/横移按住推断 |
| `render_tests.blood` | 8 个终端渲染测试：中文标签、宽字符占位、64×24 下 63 列操作栏完整显示 |
| `gui_tests.blood` | 13 个图形版测试：千分位格式、准备态、帧驱动重力、操作分发、暂停冻结、失焦自动暂停、Game Over / 新纪录 / 重开、升级加速、退出保存、消行特效字段、`ui.Scene` + `FakeShell` 无头帧构建 |
| `docs/design-research.md` | GitHub 案例调研与设计取舍 |
| `package.blood` / `package.lock` | 依赖 `terminal` 和 `ui`（`ui` 附带 `abi`、`ui.*` 内核包） |

## 验证

```powershell
$blood = "$env:LOCALAPPDATA\Programs\Blood\bin\blood.exe"
& $blood test      # 77 tests passed
& $blood check     # ok: check
& $blood lint      # 退出码 0；本项目文件无告警，仅透传外部依赖的 advice
& $blood build tetris.gui.main -o tetris.exe
& $blood build tetris.main -o tetris-cli.exe
```

**图形版实测**（Windows 11 + Windows Terminal 所在桌面，1600×900）：启动 `tetris.exe` 后用 `PrintWindow` 截图逐帧核对，并用 `PostMessage` 注入真实键盘消息 / 鼠标点击：

- 准备界面按 `Enter` 或点击「开始游戏」→ 开始，方块按 800 ms 节拍自动下落，幽灵块落在正确位置；
- 方向键 + `Space` 硬降：竖 I 落到第 3 列，得分 30，下一个 Z 块生成；
- `C` 暂存：橙色 L 进入暂存，蓝色 J 成为活动块，预览队列前移；
- `P` 暂停：出现「已暂停」遮罩、右栏主按钮变「继续游戏 · P」，`P` 恢复；
- 连续空格堆到顶部：出现「游戏结束」遮罩、「新纪录！」金色徽章与本局得分，`tetris-best.txt` 写成 172，`Enter` 开始新一局且最高分保留为 172；
- 鼠标点击右栏「退出游戏」：进程退出，最高分仍在；
- 用临时演示入口把 `fx_at_ns` / `levelup_at_ns` 调到录制时刻，确认「本次 +1320」「升级！等级 2」浮层、消行横带与粒子的位置和颜色；演示文件已删除，不留在仓库里。

**终端版实测**：Windows Terminal 中 `readcon` 逐格读取控制台缓冲区 + 真实控制台按键注入，确认 64×24 布局、中文宽字符对齐、空格硬降、`C` 暂存、`P` 暂停冻结与恢复、堆顶「游戏结束」、`Q` 退出与最高分写入。

> 注：图形版与普通终端没有可靠的按键松开事件，按住状态靠系统按键连发推断；同时按住两个方向/软降键时，系统通常只连发最后按下的键，先按的那个会自动横移/软降会暂停。
