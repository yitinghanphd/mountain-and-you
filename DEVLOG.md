# 山与你 · The Mountain and You
## 开发日志 · Dev Log

*Last updated: 2026-03-29（移动端适配测试 · 触控区域修复）*

---

## 已完成 · Done

### 第一幕 · Act I — 山脚 · The Foot of the Mountain
- SVG 场景：极简三角山 + 远山淡影 + 地面线 + 5 颗微闪星星（dawn 氛围）
- 小人站在山脚，正面朝山，头盔弧线 + 手脚圆点细节
- 风线从左侧飘入，极淡，慢速动画（4.8s）
- 叙事三行，衬线字体，大留白；三选择 + 结果 + 状态提示
- 状态逻辑：选 A → focus +2；选 B → focus +1；选 C → stamina -1, instinct +1

### 第二幕 · Act II — 第一段岩壁 · The First Pitch
- SVG 场景：小人攀在约 33% 高处，攀爬姿势（一臂上举）
- 虚线路径从山脚延伸至小人；风线更粗更快（2.4s）；松石颤抖动画
- 状态逻辑：选 A → focus +1, instinct +1；选 B → focus +1；选 C → stamina -2, instinct +1

### 第三幕 · Act III — 迷雾地带 · The Mist
- SVG 场景：山轮廓极度减淡（opacity 0.3–0.4），三层雾气色块慢速漂移
- 小人约 52% 高处；来路虚线半透明消失在雾中
- 状态逻辑：选 A → instinct +2；选 B → focus +1；选 C → instinct +1, focus -1, stamina -1

### 第四幕 · Act IV — 休息台 · The Ledge
- SVG 场景：小人坐在约 65% 高处的窄小平台，背靠山壁
- 新增 `pose: 'sit'`：短躯干 + 双腿向右 + 双臂（一靠壁、一搭膝）
- 无天气特效，留白最大，最安静的一幕
- 状态逻辑：选 A → stamina +2, instinct +1；选 B → focus -1, stamina -1；选 C → focus +1, instinct +1

### 第五幕 · Act V — 山的记忆 · The Mountain's Memory
- SVG 场景：小人攀在约 75% 高处，一手触碰岩壁刻痕（×）
- 新增 `pose: 'touch'`：身体贴壁，左臂水平伸出，右臂支撑
- 刻痕以极细线段绘制（opacity 0.5），嵌在山坡表面
- 状态逻辑：选 A → focus -1, instinct +1；选 B → focus -1；选 C → instinct +1

### 第六幕 · Act VI — 暗夜段 · The Dark Passage
- SVG 场景：小人攀在约 81% 高处（cx=137, cy=57），攀爬姿态
- 夜晚星星重现：复用 `.star-a`～`.star-e` twinkle 动画，fill `#aaa`（偏冷偏亮），与第一幕清晨星空呼应；另加 2 颗辅助星增加层次
- **暗夜主题**：进入第六幕时 `body` 加 `.night` class（离开时自动移除）
  - 背景 `#0e1117`，奶油白山体自然呈现月光剪影效果
  - 叙事文字 `#e8e4dc`（须明确覆盖 `#narrative p { color: var(--ink) }`，否则继承失效）
  - 小人颜色 `#b0acaa`（暗背景下可见）；climber() 新增可选 `clr` 参数
- 状态逻辑：选 A → focus +2, stamina +1；选 B → instinct +2；选 C → instinct +1, focus +1, stamina -1

### 结局视觉打磨 · Ending Visual Polish（2026-03-25）

**深色基调统一**
- 三个结局均接续第六幕的暗夜氛围，`renderEnding()` 改为 `classList.add('night')`（原为 `toggle('night', n===3)`）
- 重新开始后由 `renderAct(1)` 的 `toggle('night', n===6)` 自动还原浅色 ✓

**结局一（登顶）视觉重做**
- 星星换为夜间色调 `#c8c4bc`（原 `#b8b4a8`），补充 2 颗弱星增加深度
- 右上角添加月亮：圆轮廓 `cx=280, cy=18, r=10`，不填充，描边极淡
- 月光：从月亮延伸一道细斜线（非面积光柱），stroke-width=0.7 + 0.4，opacity=0.28 + 0.14
- 山顶双层光晕：`r=22` 和 `r=12`，填充 `#e8e4d8`，极低透明度（0.05/0.07）
- 删除原水平风线；小人颜色改 `#c8c4bc` 适配深色背景

**结局二（撤退）视觉重做**
- 删除浅白色薄雾层（`#fafaf8`，与深色背景逻辑矛盾）
- 新增 12 条斜向风雨线，左上→右下约 30° 倾角，两侧对称分布，stroke `#b0aca4`
- 路径和绳子颜色调暗（`#8a8680`）以适配夜色；小人颜色改 `#b0acaa`

**结局三（坠落）绳子修正**
- 删除原穿越身体中心的直线绳子
- 新增岩钉锚点：左坡近顶 `cx=153, cy=36`（正好在左坡斜面上），圆圈 + 斜向短线（模拟岩钉朝向）
- 新绳子：`M153,36 Q138,46 130,58 Q127,72 130,85`——从锚点向外弧出（坠落后绳子弧度的物理感），侧过小人身体延伸至脚下

---

### 月光与结局视觉 · Moonlight & Ending Visual Polish（2026-03-25 第二轮）

**月光方案全面重做**
- 问题诊断：原细线方案（两条 stroke line）是「物体」的视觉语言，在深色背景下读成绳子而非光
- 核心认知：**线有起点终点，是物体；光是扩散的、漫射的、无边界的**
- 新方案完全去掉所有 `<line>` 月光元素，改为三层漫射叠加：
  1. **月亮本体**：从空心轮廓改为软填色（`fill="#ddd8c4" opacity="0.38"`）+ 轮廓描边 + 三层同心晕圈（r=10/20/32），自然的光源感
  2. **月光环境光**：`radialGradient`（`gradientUnits="userSpaceOnUse"`，圆心对准月亮坐标 280,18，半径 230），覆盖整个 SVG rect——右上方天空微亮，像真实月夜中整个空间被月光弥漫而非被"照射"
  3. **山顶受光面**：多层同心圆叠加（r=10/20/32，opacity 0.04→0.06→0.09），峰顶有被月光照亮的质感

**新增 MOUNTAIN_SUMMIT 变体**
- 发现：MOUNTAIN_BASE 的两条岩壁脊线（从峰顶 160,28 延伸至 128,102 和 192,107）+ 峰顶小圆圈，在深色夜晚背景下读成「缆绳 + 滑轮」，与三个结局的故事都产生干扰：
  - 结局一：脊线 + 小人四肢 → 整体像天线塔
  - 结局二：脊线末端紧贴下山小人 → 像被从峰顶悬吊
  - 结局三：峰顶圆圈 + 脊线与实际锚点/绳子系统产生视觉混淆
- 新建 `MOUNTAIN_SUMMIT`：保留山型三角轮廓 + 地面线，**去掉脊线和峰顶小圆圈**
- 三个结局全部改用 `MOUNTAIN_SUMMIT`（原用 `MOUNTAIN_BASE`）
- 脊线仍保留在六幕游戏场景中——那里是"岩壁纹理"的语言；结局是"定格"的语言，不需要过程感的杂线

---

### hang 姿态双重身体线修正（2026-03-25 第三轮）

**问题描述**
结局三小人头部正下方多出一条短竖线，导致四肢看起来变成五根——整体身型不对。

**根本原因**
`climber()` 函数的基础模板（`let d = ...`）在所有姿态下都会先绘制一条竖向身体线（`cx, by` → `cx, by+9`），再由各姿态分支追加四肢。`hang` 分支自己绘制了一条倾斜约 40° 的身体线，但基础的竖向线并没有被抑制——两条身体线叠在头部以下，产生"多余一根线"的视觉错误。

**修复方式**
将基础身体线改为条件渲染：
```javascript
// 修改前：无论什么姿态都画竖向身体线
<line x1="${cx}" y1="${by}" x2="${bx2}" y2="${by2}" .../>

// 修改后：hang 姿态跳过，其余不变
${pose !== 'hang' ? `<line x1="${cx}" y1="${by}" x2="${bx2}" y2="${by2}" stroke="${s}" stroke-width="1.1" stroke-linecap="round"/>` : ''}
```
`hang` 分支自己的斜向身体线保留，从 `(cx+2, by)` 到 `(cx+9, by+9)`，约 40° 倾角，坠落感完整。

**验证**
Chrome 放大预览：头部以下只有一条斜体线，右手向锚点方向伸出，双腿自然下垂，身型正确。

---

### 文字微调 · Copy Polish（2026-03-26）

**结局一（登顶）**
- `"Wind comes from every direction — no longer resistance."` → `"Wind comes from every direction, no longer resistance."` （em dash → 逗号，节奏更流畅，去掉停顿感）
- `"Focus and instinct — both present."` → `"Focus and instinct, both present."` （em dash → 逗号，语气更平和落定）

**结局二（撤退）**
- `"Not defeat — another kind of listening."` → `"Not defeat. Another kind of listening."` （em dash → 句号，断句更有力，两句独立更有重量）

---

### 视觉打磨 · Visual Polish（2026-03-26）

**第六幕：流星动画**
- 在现有星空基础上加入三条流星（`<line class="meteor-1/2/3">`），SVG 坐标分别位于天空左中右
- 动画设计：`@keyframes meteor-fly`，单次可见约 0.9s（`opacity: 0 → 0.85 → 0`，同步 `translate(0,0) → (-42px, 21px)`），整体周期 13s / 17s / 21s，延迟 0s / 6s / 12s——视觉上随机出现
- 修复静态线 bug：`meteor-2`/`3` 有 delay，delay 期间 `opacity` 默认值为 1 导致静态线可见。修复：加 `animation-fill-mode: backwards`，delay 期间强制应用 0% 帧（`opacity: 0`）
- 方向：右上→左下（经典流星轨迹），颜色沿用夜空色系 `#e8e4dc / #ddd8d0`，与星星风格统一

**结局二（撤退）+ 结局三（坠落）：流星**
- 两个结局均在深色夜空中加入流星，与第六幕共享同一套 CSS 动画类
- 结局二：2 条流星，定位在天空中央（避开两侧风雨线区域），颜色略暗 `#c8c4bc`（与撤退氛围匹配）
- 结局三：3 条流星（同第六幕布局），与已有星星共存，夜空层次更完整

**第三幕（迷雾地带）：迷雾效果全面升级**
- **问题**：原方案三层纯色矩形（`<rect>`）横向漂移，边缘硬，无雾气质感，不贴合「雾涌上来了」的叙事
- **升级一 — SVG 滤镜**：新增两组 `feGaussianBlur` 滤镜（`stdDeviation="5 18"` / `"3 12"`，y 轴 blur 大于 x 轴），作用于雾气矩形。结果：矩形上下边缘从硬边变为柔软渐隐的雾气质感
- **升级二 — 上涌动画**：将四层雾气位置下移（`y=50–72`），`@keyframes mist-rise` 和 `mist-rise-b` 从低位（`translateY +14/16px`，稀薄）上升至高位（`translateY -10/-12px`，稠密）再散开，循环往复，贴合「雾从山下涌上来」的视觉意图
- **升级三 — 层次错开**：4 层独立动画（9s/13s/11s/15s，延迟 0s/3s/5s/8s），不同节奏交叠，形成连续、非均匀的涌动感
- CSS 类名由 `mist-layer` 统一改为 `mist-layer / mist-layer-b / mist-layer-c / mist-layer-d`，各自对应不同周期和动画曲线

### 结局系统 · Ending System（2026-03-25 完成）

**状态重设计**
- stamina 初始值 3 → 10（为六幕旅程留出足够余量）
- 全部 18 个选项的数值按新设计文档重写（旧版 sync/timing/patience 改为只用 focus/stamina/instinct）
- 每幕 `choose()` 中新增静默基础体力消耗 -1（不显示给玩家）

**结局触发公式**
```
体力 ≤ 0（任意幕选完后立即检查）→ 结局三：坠落与重来
体力 > 0，focus ≥ 0，focus + instinct ≥ 8 → 结局一：登顶
体力 > 0，其余 → 结局二：撤退
```

**结局页面（三幕共用渲染函数 renderEnding(n)）**
- 结局一（登顶）：小人站于峰顶，双手下垂，暖色调，叙事写山顶的宁静
- 结局二（撤退）：小人面朝下、坐式姿态，雾气升起，叙事写从容离开
- 结局三（坠落）：新增 `pose: 'hang'` 悬挂姿态，暗夜主题（body.night），叙事写悬空一刻
- 每个结局有：叙事段落 + 描述信号句 + 可折叠「查看详情」（显示最终 focus/instinct/stamina）
- 底部「重新开始」按钮，完整重置所有状态和 DOM 结构
- 语言切换在结局页面同样有效

### 全局系统
- 单文件 HTML + CSS + JS，零依赖，约 950 行
- 多幕结构：`ACTS` 数据对象 + `SCENES` SVG 生成函数，`renderAct(n)` 统一渲染
- 幕间过渡：stage fade out (0.65s) → 内容更新 → fade in，自动滚回顶部
- 选项动画：opacity 淡出 → max-height 折叠 → 结果上移填充（总 ~750ms）
- 中/EN 语言切换：任何时刻可切，当前幕全文同步翻译
- 小人姿态：`'stand' | 'climb' | 'sit' | 'touch' | 'hang'`（+ 可选颜色参数）
- 隐藏状态系统：`focus / stamina / instinct`（timing/patience/sync 保留但不再驱动结局）

---


### 移动端适配测试 · Mobile Responsiveness Test（2026-03-29）

**测试设备**：iPhone 17（393×852）模拟；iPad（768×1024）参考对比

**测试范围**：六幕 + 三结局，五项检查点（文字完整性 / 触控区域 / SVG 自适应 / 叙事字体 / 结局视觉）

**结论：布局整体通过**
- SVG（320px fixed）在 393px 屏幕内正常适应，无横向溢出
- 叙事文字 16px serif，三行文字舒适可读
- 夜间模式 CSS 覆盖正确（第六幕 + 三结局）
- 六幕及三结局 SVG 特效全部完整渲染（迷雾滤镜 / 月光 radialGradient / 风雨线 / 弧形绳子）
- iPad 与 iPhone 内容宽度相同（均受 max-width: 340px 约束），无额外问题

**已修复：触控区域（Touch Target）**
四处按钮触控高度不足（< 44px），均通过加大 padding 修复，文字外观不变：

| 按钮 | 修复前 | 修复后 |
|---|---|---|
| 语言切换（EN / 中） | 18px | 47px |
| · 查看详情 · | 22px | 46px |
| 重新开始 | 35px | 48px |
| 继续 → | 30px | 46px |

CSS 改动：
- `#lang-toggle`: `padding: 0.2rem 0.4rem` → `padding: 1.1rem 1rem`
- `#details-toggle`: `padding: 0.25rem 0.5rem` → `padding: 1rem 1rem`
- `.restart-btn`: `padding: 0.5rem 1.4rem` → `padding: 0.9rem 1.8rem`
- `#continue-btn`: `padding: 0.4rem 1.4rem` → `padding: 0.9rem 1.4rem`

**已记录、暂不修改**
- 英文版 signal 文字在 340px 内容宽度下换行（4 处：第五幕、结局一、二、三）→ 设计上允许换行
- 第六幕暗夜 signal 对比度约 2.6:1（`#52526a` on `#0e1117`）→ 设计意图「轻语」，待真机测试再决定
- 结局一月亮位置（cx=280, 最外晕圈右边缘距 SVG 右界 8px）→ 视觉效果可接受，保持现状

## 待完成 · To Do

### 下一步 · Next（大框架完成，进入细节打磨阶段）

**文字层（优先级最高）**
- [ ] **整体叙事通读**：从头到尾通读中英文，检查语气一致性、错别字、标点
- [ ] **结局叙事润色**：确认三段结局叙事的最终版本；检查中英文语气是否对称，结局感是否足够
- [ ] **结局信号句**（signal）：每个结局一行，确认符合「极简」原则，与叙事不重复
- [ ] **状态提示文字**（status hint）：检查 18 个选项的提示语（zh/en）格式是否统一

**视觉层**
- [ ] **幕间视觉节奏复审**：通玩一遍，检查每幕 SVG 与叙事情绪是否匹配（构图、线重、留白）
- [ ] **第六幕 → 结局 过渡**：fade 已有，可评估是否需要额外的情绪过渡（如结局一短暂的背景色变化）
- [ ] **英文版字体/行距**：确认英文叙事在 serif 字体下换行不奇怪

**工程层**
- [x] **移动端适配**：第一轮测试完成（2026-03-29），见「移动端适配测试」章节；< 375px 极窄屏暂未测试
- [ ] **结局小人坐标表校对**：DEVLOG 坐标表中结局二、三数值为旧版，已与代码不符（见下方更新）

---

## 技术备忘 · Technical Notes

### 路径问题
项目文件夹路径含 Unicode 右引号（`Desktop - Yiting's MacBook Air`，U+2019）：
- shell 命令 `ls`/`cat` 及 `preview_start` MCP 工具无法解析
- **解法**：所有文件读写用 `python3` 脚本；预览用 `/tmp/serve.py`（`http://localhost:8765`）
- `/tmp/serve.py` 内容：`os.chdir('/tmp/mountain_game')` + `SimpleHTTPRequestHandler`
- 每次修改 index.html 后需同步 copy 到 `/tmp/mountain_game/index.html`

### SVG 小人坐标
山高 150px（viewBox: 地面 y=178，峰顶 y=28）。左坡公式：`slope_y = 175 − (cx − 60) × 1.47`，小人 `cy` 必须 ≤ `slope_y(cx)`。

| 幕 | cx | cy | 高度占比 | 姿态 |
|---|---|---|---|---|
| I   | 143 | 158 | 13% | stand |
| II  | 107 | 128 | 33% | climb |
| III | 118 | 100 | 52% | climb |
| IV  | 127 | 80  | 65% | sit |
| V   | 132 | 68  | 75% | touch |
| VI  | 137 | 57  | 81% | climb |
| 结局一 | 160 | 14 | 100% | stand（峰顶正上方）|
| 结局二 | 127 | 80 | 65% | stand（山腰，面朝下） |
| 结局三 | 130 | 52 | 78% | hang（悬挂，锚点 153,36）|

### 暗夜模式 CSS 覆盖陷阱
`#narrative p` 明确设了 `color: var(--ink)`，导致 `body.night { color }` 继承失效。
必须用 `body.night #narrative p { color: #e8e4dc; }` 明确覆盖。同理适用于任何结局幕有明确 color 规则的元素。

### 状态系统（最终版）
初始值：`{ focus: 0, stamina: 10, instinct: 0, timing: 0, patience: 0, sync: 0 }`

| 变量 | 含义 | 结局影响 |
|---|---|---|
| `stamina` | 体力 | **是**——归零触发坠落 |
| `focus` | 专注度 | **是**——需 ≥ 0 且 focus+instinct ≥ 8 |
| `instinct` | 直觉 | **是**——参与 focus+instinct 阈值 |
| `sync` | 与山同频 | 保留但不再驱动结局 |
| `timing` | 时机感 | 保留但不再驱动结局 |
| `patience` | 耐心 | 保留但不再驱动结局 |

典型路径参考（全选 A）：stamina 结局=7，focus=4，instinct=5，→ 结局一（4+5=9 ≥ 8）

### 幕间折叠动画时序
```
0ms    → choices hidden（触发 opacity 淡出）
350ms  → max-height 折叠开始
750ms  → renderResult() 显示
1600ms → continue 按钮出现
```

---

## Lessons Learned

### 单 JS 对象的 duplicate key 问题
JS 中对象字面量如有重复 key，后者静默覆盖前者，不报错。
在修复 `ACTS` 对象时，曾因 patch 脚本失误留下重复的 `4:` key，导致旧版 applyState 一直在运行，排查费时。
→ **教训**：每次 patch 后用 `html.count('4:')` 等方式验证 key 唯一性。

### `btn.disabled = !nextAct` 与结局系统的冲突
原逻辑用 `!ACTS[currentAct].nextAct` 判断是否为末幕并禁用按钮（显示"待续…"）。
新增结局系统后，第六幕 `nextAct: null` 导致按钮永远禁用，玩家无法进入结局。
→ **教训**：新增功能前检查所有依赖旧逻辑的 UI 状态（按钮、文字、class）。
→ **修复**：`btn.disabled = false`（结局触发由 `nextAct()` 内部 `determineEnding()` 处理），Act 6 `continueBtn` 改为"查看结局"。

### Python patch 脚本的精确性
用 `str.replace()` 做多行代码替换时，必须与文件内容完全一致（含缩进、换行符）。
曾因 replace anchor 不够精确，误删 Acts 4-6 整块代码，需手动重新插入。
→ **教训**：每次 replace 前先 `html.count(old)` 确认只有 1 处匹配；写入后立即做 verification checks。

### classList.add vs toggle 的语义差异
`body.classList.toggle('night', n === 3)` 会在 n≠3 时**主动移除** night class。
当所有结局都需要深色模式时，应改为 `classList.add('night')`，让 `renderAct(1)` 里的 toggle 逻辑负责清除。
→ **教训**：toggle 带第二参数是"强制设置到某状态"，有时候 add/remove 语义更清晰。

### 文件预览服务器的 CWD 陷阱
`python3 -m http.server` 会在启动时读取 CWD，而 Claude preview MCP 的 CWD 是含 Unicode 引号的路径，导致 `PermissionError`。
→ **修复**：用 `/tmp/serve.py` 显式 `os.chdir('/tmp/mountain_game')` 后再启动服务器。

### 预览服务器不自动同步源文件
`/tmp/serve.py` 服务目录是 `/tmp/mountain_game/`，与项目源目录完全独立。
每次修改 `index.html` 后**必须手动 `cp index.html /tmp/mountain_game/index.html`**，否则浏览器看到的是旧文件。
浏览器 cache 也是独立问题——重新启动 server 不会清除浏览器缓存，需用 `?v=xxx` 参数强制重新加载。
→ **教训**：验证改动是否生效时，先 `fetch('/index.html', {cache:'no-store'})` 检索源文件确认，再运行逻辑。

### SVG 深色背景上的低透明度填充问题
在 `body.night`（背景 `#0e1117`）下，用低透明度白色面积块（如 `fill="#e8e4d8" opacity="0.03"`）模拟月光束，实际渲染为类似暗色阴影的矩形，效果相反。
原因：低透明度的浅色在极深背景上混合后，与背景色差不足，反而在白色山体上造成轻微压暗的视觉对比——JPEG 压缩进一步放大了这种感知差异。
→ **解法（第一轮）**：改用细线 stroke，width ≤ 1，opacity 0.15–0.30。但细线仍有"物体"感，视觉上读成绳子而非光。
→ **解法（第二轮，最终）**：彻底放弃线性表达。用 `radialGradient`（`gradientUnits="userSpaceOnUse"`）漫射光 + 同心晕圈 + 多层叠加圆。**光没有起点和终点，它弥漫；线有，所以线不是光。**

### 同一 SVG 元素在不同背景下的视觉语言切换
山的岩壁脊线（`stroke="#d8d5cf"`，连接峰顶与山腰）在浅色背景下读作"岩壁纹理"，在深色背景下（`body.night`，`#0e1117`）读作"缆绳"。
同一元素，背景色不同，视觉语言完全不同。
→ **教训**：为不同叙事语境（过程/结局、白天/夜晚）维护独立的视觉资产（如 `MOUNTAIN_BASE` 和 `MOUNTAIN_SUMMIT`），不要假设同一资产在所有语境下都能正确表意。

### 结局场景是"定格"，过程场景是"流动"
岩壁脊线在游戏六幕里传达"还在攀爬、还有过程"，在结局里变成干扰。
→ **教训**：结局画面应当"干净"——去掉一切暗示"过程"或"方向"的线条，只保留轮廓和人物。

### 结局绳子的物理感
直线绳子（SVG `<line>`）无论多精确，都缺乏重力感。攀岩坠落后被绳子接住的场景里，绳子应有向外弧出的曲线——人从岩壁上脱手向外坠落，绳子在制停瞬间呈弧形张力。
→ 使用 `<path d="M... Q... ...">` 贝塞尔曲线，让绳子从锚点略向外弧，再拉回小人侧方，视觉上自然传达"坠落后被接住"的物理逻辑。

---

### climber() 基础模板与姿态分支的覆盖关系
`climber()` 的 `let d = ...` 基础模板会先画头圆、发弧、还有一条竖向身体线，再进入各姿态分支追加四肢。
新增 `hang` 姿态时，分支里画了斜向身体线，但忘记抑制基础的竖向线——两条线叠加，头下多出一根短线。
→ **教训**：为 climber 新增姿态时，检查基础模板中的每一个元素是否需要在该姿态下「跳过」。有自定义躯干方向的姿态（如倾斜、平躺）必须条件屏蔽基础身体线。
→ **修复**：`$\{pose !== 'hang' ? \`<line ...身体线.../>\` : ''}` ——在模板内使用逗号表达式条件渲染。

## 设计原则备忘 · Design Principles

- **空白即设计**：每幕确认留白节奏，不因加内容而塞满
- **动静交替**：静（I）→ 动（II）→ 内（III）→ 静（IV）→ 深（V）→ 暗（VI）→ 开（结局）
- **状态不显数字**：玩家只通过文字感受选择后果；结局「查看详情」为可选折叠
- **山不配合急迫**：选 C 系列（冲动）通常消耗体力，但有自己的哲学
- **每幕信号极简**：signal 是全页字数最少的一行
- **小人是见证者**：姿态（站→攀→攀→坐→触→攀→站/坐/悬）反映与山的关系演变
