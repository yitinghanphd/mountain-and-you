# 山与你 · The Mountain and You
### 游戏设计文档 · Game Design Document

---

> **Version 2.0** — 当前实装版本，见文末
> **Version 1.0** — 原始设计稿，保留作为迭代记忆，见下方

---

# Version 1.0（原始设计稿）
*写于开发初期，是最初的构想与意图。部分内容在实装过程中有所演变。*

---

## 一、游戏概述 · Overview

**类型 / Genre**
叙事文字游戏 · Narrative text game

**核心体验 / Core Experience**
玩家与山的对话。山有自己的节奏，玩家学会倾听。
A dialogue between the player and the mountain. The mountain has its own rhythm; the player learns to listen.

**视角 / Perspective**
第二人称 · Second person ("你" / "you")

**技术规格 / Tech**
单文件 HTML + CSS + JavaScript · Single-file HTML/CSS/JS

**风格 / Visual Style**
极简 ASCII · Minimalist ASCII
- 纯文字 + 极少视觉符号（▲ · — ／ ）
- 小人用简笔线条，山用三角轮廓
- 叙事文字用衬线字体（serif）
- 状态提示用极小字体，淡色显示
- 大量留白，空白即设计

---

## 二、核心循环 · Core Loop

```
山发出信号 → 玩家感知 → 玩家用身体回应 → 叙事结果出现 → 进入下一幕
Mountain signals → Player perceives → Player responds with body → Narrative result → Next act
```

**设计原则 / Design Principles**
- 选择没有绝对对错，只有不同的哲学
- 状态值隐藏，只通过文字感受
- 山不配合急迫，它只有自己的节奏
- 每一幕动静交替，玩家不会持续紧绷

---

## 三、七幕结构 · Seven-Act Structure

```
相遇 → 倾听 → 失去 → 停顿 → 相认 → 穿越 → 抵达
静      动      内      静      深      暗      开

Encounter → Listen → Lost → Pause → Recognise → Through → Arrive
Still    → Move  → Inward → Still → Deep    → Dark   → Open
```

---

## 四、完整叙事 · Full Narrative

---

### 第一幕：山脚 · Act I : The Foot of the Mountain
**主题 / Theme：相遇 · Encounter**

**画面 / Scene**
清晨，山脚。天上有星星（稍后消失）。小人站在山前，地面有一条细线。风线极淡。

**叙事 / Narrative**
```
清晨。山在你面前。
雾还没散。
岩壁是冷的——你的手触碰到第一块石头。

Dawn. The mountain stands before you.
The mist has not yet lifted.
The rock face is cold — your hand finds the first stone.
```

*风从左边来。· Wind comes from the left.*

---

**选择一 / Choice A**
> 闭上眼睛，先听
> *Close your eyes. Listen first.*

山的声音比你想象的更多。风在峰顶盘旋，岩缝里有水的低鸣。你的呼吸慢下来。身体还没动，但你已经在路上了。

*The mountain holds more sounds than you expected. Wind circles the peak; water murmurs deep in the cracks. Your breath slows. Your body hasn't moved — but you are already on your way.*

`· 专注 +1　体力稳定`
`· Focus +1 · Stamina steady`

---

**选择二 / Choice B**
> 抬头，读路线
> *Look up. Read the route.*

你仰头看。路线像一首还没读懂的诗——有几段清晰，有几段消失在雾里。你记住了能记住的，其余的，交给脚下。

*You look up. The route reads like a poem you don't yet understand — some passages clear, others dissolved in mist. You remember what you can. The rest, you leave to your feet.*

`· 路线已知　未知留存`
`· Route mapped · Mystery remains`

---

**选择三 / Choice C**
> 直接开始往上
> *Just start climbing.*

第一步很好。第二步，手滑了一下。山没有等你准备好——它只是在那里。你调整呼吸，继续。有些东西，只能在动中学。

*The first move feels right. The second — your hand slips. The mountain didn't wait for you to be ready. It never does. You adjust your breath and keep going. Some things can only be learned in motion.*

`· 体力 -1　直觉 +1`
`· Stamina -1 · Instinct +1`

---

### 第二幕：第一段岩壁 · Act II : The First Pitch
**主题 / Theme：倾听 · Listen**

**画面 / Scene**
小人在山腰偏下，虚线显示走过的路。风线变粗，有动画。松石微微震动。

**叙事 / Narrative**
```
你已经走了一半。
风变大了。岩壁开始震动。
脚下一块石头，松动了。

You are halfway up the first pitch.
The wind has grown.
The rock face trembles — and beneath your foot, a stone shifts.
```

*山在说话。你听到了吗？ · The mountain is speaking. Are you listening?*

---

**选择一 / Choice A**
> 贴近岩壁，感受它的温度
> *Press close to the rock. Feel its temperature.*

冷。岩壁像是冷峻的智者。你感觉到它的重量传进手掌：山没有要你走，它只是在问你是否真的在这里。

*Cold. The rock face is like a stern, ancient sage. Its weight travels through your palms: the mountain isn't asking you to leave. It's asking if you're truly here.*

`· 与山同频　专注 +1`
`· In sync with the mountain · Focus +1`

---

**选择二 / Choice B**
> 停下来，等风先过去
> *Stop. Wait for the wind to pass.*

你屏住呼吸。风在你耳边尖叫，然后——沉默。石头没有掉。山又恢复了它的节奏，像什么都没发生过。有时候，不动就是最好的动作。

*You hold your breath. The wind screams past your ear — then silence. The stone holds. The mountain returns to its rhythm, as if nothing happened. Sometimes, stillness is the most powerful move.*

`· 体力保存　时机 +1`
`· Stamina preserved · Timing +1`

---

**选择三 / Choice C**
> 加快速度，趁乱往上冲
> *Push harder. Use the chaos to move up.*

你往上冲了三步。第四步，手找不到支点。你悬在半空里，心跳声突然很大。山不配合你的急迫——它从来都不。你慢下来，重新感受脚下。

*Three moves, fast. On the fourth, your hand finds nothing. You hang in mid-air, your heartbeat suddenly loud. The mountain does not accommodate urgency — it never has. You slow down. You find your feet again.*

`· 体力 -2　教训 +1`
`· Stamina -2 · Lesson +1`

---

### 第三幕：迷雾地带 · Act III : The Mist
**主题 / Theme：失去 · Lost**

**画面 / Scene**
山的轮廓几乎消失，只剩脚下一小块岩石清晰。小人在山腰偏上。四周用极淡的色块暗示雾气。

**叙事 / Narrative**
```
雾涌上来了。
路线消失了。
你只能看见脚下这一步。

The mist rolls in.
The route disappears.
All you can see is the single step beneath you.
```

*山沉默。· The mountain is silent.*

---

**选择一 / Choice A**
> 相信脚下，继续移动
> *Trust your feet. Keep moving.*

雾里没有路线，但身体记得怎么移动。你一步一步，不想太远的地方。奇怪的是——失去视线之后，你反而更清醒了。

*There is no route in the mist — but your body remembers how to move. One step. Then another. You stop thinking about what's ahead. Strangely, losing sight makes everything clearer.*

`· 直觉 +1　与山同频`
`· Instinct +1 · In sync with the mountain`

---

**选择二 / Choice B**
> 停下来，等雾散
> *Stop. Wait for the mist to clear.*

你贴着岩壁，一动不动。雾是冷的，湿的，钻进每一条缝隙。时间变得很奇怪——你不知道等了多久。但你没有慌。

*You press against the rock and go still. The mist is cold, wet, finding every gap. Time becomes strange — you lose track of how long you've waited. But you are not afraid.*

`· 体力保存　耐心 +1`
`· Stamina preserved · Patience +1`

---

**选择三 / Choice C**
> 往回看，确认来路
> *Look back. Find where you came from.*

你低头——来路也消失了。上面看不见，下面也看不见。只有现在，只有这块石头。某种奇怪的自由感，从胸口升起来。

*You look down — the way back has vanished too. Above, nothing. Below, nothing. Only now. Only this stone. Something strange and light rises in your chest.*

`· 失去方向　获得当下`
`· Direction lost · The present found`

---

### 第四幕：休息台 · Act IV : The Ledge
**主题 / Theme：停顿 · Pause**

**画面 / Scene**
小人坐在一个窄小的平台上。山壁在背后。周围是开阔的空气。这一幕是最安静的。

**叙事 / Narrative**
```
一个窄小的平台。
你停下来了。
身体感谢你，心却停不下来。

A narrow ledge.
You stop.
Your body is grateful. Your mind is not.
```

*往上还有多远，你不知道。· How much further, you cannot tell.*

---

**选择一 / Choice A**
> 坐下来，什么都不想
> *Sit. Think of nothing.*

你坐在岩石上，背靠山壁。风从远处来，不急。你发现自己只是在呼吸——没有目的，没有方向。这是很久以来第一次，你只是在这里。

*You sit against the rock face. The wind comes from far away, unhurried. You find yourself simply breathing — no goal, no direction. For the first time in a long while, you are just here.*

`· 体力恢复　心静`
`· Stamina restored · Mind at rest`

---

**选择二 / Choice B**
> 往上看，估算剩余的路
> *Look up. Estimate what remains.*

还很远。或者没那么远——从这个角度很难判断。你意识到，你一直在用"还有多久"来撑着自己。但山不在乎你的计划。它只有它自己的高度。

*Still far. Or perhaps not — it's hard to tell from here. You realise you've been measuring yourself against the summit all along. But the mountain has no interest in your calculations. It only has its own height.*

`· 路线重新评估　执念 -1`
`· Route reassessed · Attachment -1`

---

**选择三 / Choice C**
> 问自己：为什么要继续
> *Ask yourself: why go on.*

沉默。然后，一个很小的答案从某个地方冒出来：似乎不只是为了登顶，而是因为这个过程让你感觉到自己是活着的。你不确定这个答案够不够好。但它是真的。

*Silence. Then, from somewhere small, an answer surfaces — not just the summit, but this: the climb makes you feel alive. You're not sure if that's reason enough. But it's true.*

`· 动机清晰　继续的理由找到了`
`· Motive clear · A reason to continue`

---

### 第五幕：山的记忆 · Act V : The Mountain's Memory
**主题 / Theme：相认 · Recognition**

**画面 / Scene**
小人的手贴在岩壁上，岩壁上有一道细细的刻痕。可用极细线条暗示。

**叙事 / Narrative**
```
你的手摸到一道痕迹。
不是岩石的纹理——是人留下的。
有人在你之前到过这里。

Your hand finds a mark.
Not the texture of rock — something made by a person.
Someone was here before you.
```

*山比你更古老。它见过无数个你。· The mountain is older than you. It has seen countless versions of you.*

---

**选择一 / Choice A**
> 想象那个人是谁
> *Imagine who they were.*

也许是一个和你一样在雾里迷失过的人。也许是一个比你更勇敢的人，或者更害怕的人。你不知道他们有没有到达顶峰。但他们到过这里，留下了这道痕迹，又在这个时刻，遇见了你。

*Perhaps someone who also lost their way in the mist. Perhaps someone braver than you, or more afraid. You don't know if they reached the top. But they were here, and they left this mark — and in this moment, they have found you.*

`· 连结感　孤独 -1`
`· Connection felt · Loneliness -1`

---

**选择二 / Choice B**
> 想起自己也曾想留下痕迹
> *Remember your own urge to leave a mark.*

某一刻，你也想刻下什么——名字，日期，一个证明你来过的符号。但你没有。你想，也许真正到过一个地方的证明，不在岩石上，而在你自己身上。

*For a moment, you too want to carve something — a name, a date, a sign that you were here. But you don't. Perhaps the proof of having been somewhere doesn't live in the rock. It lives in you.*

`· 自我觉察　执念 -1`
`· Self-awareness · Attachment -1`

---

**选择三 / Choice C**
> 什么都没想，继续往上
> *Think nothing of it. Keep climbing.*

你的手离开那道痕迹，继续寻找下一个支点。也许这就是最诚实的回应——不是感慨，而是继续。山不需要你的诠释。它只需要你在这里。

*Your hand leaves the mark and finds the next hold. Perhaps this is the most honest response — not reflection, but continuation. The mountain doesn't need your interpretation. It only needs your presence.*

`· 专注 +1　当下`
`· Focus +1 · Present`

---

### 第六幕：暗夜段 · Act VI : The Dark Passage
**主题 / Theme：穿越 · Through**

**画面 / Scene**
山的轮廓变暗。小人接近山顶，位置偏高。天上出现星星——和第一幕清晨的星星呼应。

**叙事 / Narrative**
```
光线走了。
你不知道是云，还是夜来了。
身体很累，但手还在找支点。

The light is gone.
You don't know if it's cloud or nightfall.
Your body is exhausted, but your hands keep searching.
```

*然后你抬起头，看见了星星。· Then you look up, and see the stars.*

---

**选择一 / Choice A**
> 停下来看星星
> *Stop. Look at the stars.*

你已经很久没有抬头了。星星不多，但够了。你想起清晨出发时天上也有星星——你走了这么远，天空还是同一片天空。某种东西在胸口松开了。

*It has been a long time since you looked up. The stars are few, but enough. You remember the stars from this morning, at the foot of the mountain. You have come so far, and the sky is still the same sky. Something loosens in your chest.*

`· 与起点呼应　心里有了空间`
`· Echo of the beginning · Space opens within`

---

**选择二 / Choice B**
> 把黑暗当作保护，继续移动
> *Take the darkness as shelter. Keep moving.*

看不见反而自由了。没有路线可以读，没有距离可以估算，只有手和脚和岩石。你只能信任，别无选择。

*Blindness becomes freedom. No route to read, no distance to measure — only hands, feet, and rock. You can only trust. There is no other choice.*

`· 直觉 +2　与山同频`
`· Instinct +2 · In sync with the mountain`

---

**选择三 / Choice C**
> 感到害怕，但不停下来
> *Feel afraid. Keep going anyway.*

黑暗是真实的，害怕也是真实的。你没有假装它不在。但脚还是移动了，手还是抓住了下一块石头。勇气不是没有恐惧，你想——它是恐惧和继续同时存在。

*The dark is real. The fear is real. You don't pretend otherwise. But your feet move, and your hands find the next hold. Courage isn't the absence of fear, you think — it's fear and forward motion, existing at once.*

`· 诚实面对　勇气 +1`
`· Honest with yourself · Courage +1`

---

### 第七幕：结局 · Act VII : The End
**主题 / Theme：抵达或撤退 · Arrival or Return**

**画面 / Scene**
温柔的月光。小人位于山的最高处附近。风线变化——不再是阻力，而是一种邀请。

**叙事 / Narrative**
```
温柔的月光回来了。
你不知道自己离顶峰有多近，直到风变了。
不再是阻力，而是一种邀请。

The gentle moonlight returns.
You don't know how close you are to the top, until the wind changes —
no longer resistance, but something like an invitation.
```

*山还在说话。这一次，你听懂了。· The mountain is still speaking. This time, you understand.*

---

**结局一：登顶 · Ending I : The Summit**

你到了。
没有想象中的震撼，只有一种很安静的完整感。
风在这里是平的。你站着，什么都没说。
山也什么都没说。
你们之间，已经不需要语言了。

*You are here.
Not the explosion you imagined — just a quiet, complete stillness.
The wind is calm at the top. You stand in silence.
The mountain says nothing either.
Between you, words are no longer needed.*

---

**结局二：撤退 · Ending II : The Return**

你停下来了。
身体说：够了。
你听见了，你相信它。

这不是放弃——而是另一种抵达。
你已经得到了你来这里想找的东西，不在顶峰，而在某一步里，某一次呼吸里。

倾听身体，是这座山教给你的最后一课。

你开始往下走。山没有挽留你。
它从来不挽留任何人。

*You stop.
Your body says: enough.
You hear it. You trust it.*

*This is not giving up — it is another kind of arrival.
What you came for was never at the top.
It was in a single step, a single breath.*

*To listen to your body — that is the last thing the mountain taught you.*

*You descend. The mountain doesn't call you back.
It never calls anyone back.*

---

**结局三：坠落与重来 · Ending III : The Fall and the Return**

你滑了。
一瞬间，什么都没有了。
然后绳子拉住了你，你悬在半空里，喘气。
你往下看，又往上看。
山还在。你也还在。
明天，或者下一次，你会再来。
有些山，需要不止一次的相遇。

*You fall.
For a moment, there is nothing.
Then the rope catches, and you hang in the air, breathing.
You look down. You look up.
The mountain is still there. So are you.
Tomorrow, or another day, you will return.
Some mountains ask for more than one encounter.*

---

## 五、画面与技术说明 · Visual & Technical Notes

**小人 / The Climber**
- 简笔线条：圆形头 + 头盔弧线 + 身体 + 四肢
- 手脚末端有小圆点，暗示抓点/踩点
- 随幕次，小人位置从山脚逐渐上移至山顶附近
- 虚线绳子从小人延伸到山脚

**山 / The Mountain**
- 三角形轮廓，极简
- 内有两条细纹理线暗示岩壁结构
- 山顶有一个小圆圈
- 背景有极淡的远山剪影

**天气变化 / Weather per Act**

| 幕 | 天气/光线 | 特效 |
|---|---|---|
| 第一幕 | 清晨，星星 | 星星微闪 |
| 第二幕 | 上午，风 | 风线有动画，松石微震 |
| 第三幕 | 迷雾 | 山轮廓渐淡 |
| 第四幕 | 平静，开阔 | 无特效，最安静 |
| 第五幕 | 午后，光线柔和 | 岩壁上的刻痕细线 |
| 第六幕 | 夜晚，星星 | 星星重现，与第一幕呼应 |
| 第七幕 | 月光 | 风线变柔，方向改变 |

**叙事文字 / Typography**
- 叙事段落：衬线字体（font-family: serif），14px，行距 1.8
- 山的信号（斜体小字）：12px，淡色，letter-spacing 0.03em
- 选择按钮：无衬线，13px，细边框，hover 有背景色
- 选择结果：13px，左边有细线，淡色文字
- 状态提示：11px，极淡色，在结果文字下方

**语言切换 / Language Toggle**
建议加一个中/EN 切换按钮，默认显示中文，切换后显示英文。

---

## 六、给 Claude Code 的提示 · Notes for Claude Code

1. 整个游戏是一个 HTML 单文件，不需要任何框架
2. 状态值（专注、体力、直觉等）在背后追踪，但不显示数字，只影响结局的触发条件
3. 结局三种触发建议：体力归零触发坠落结局，其余根据"与山同频"积累值决定登顶或撤退
4. 每幕之间加一个简单的过场——画面渐淡，小人位置更新，天气变化
5. 建议先把一幕做完整（画面 + 叙事 + 三选择 + 结果），确认感觉对了再扩展到七幕

---

*山与你 · The Mountain and You*
*Designed with Claude · 2026*

---
---

# Version 2.0（当前实装版本）
*Updated: 2026-03-25*
*记录游戏完成后的实际状态，包含与 V1 的设计演变。*

---

## 一、游戏概述 · Overview

**类型 / Genre**
叙事文字游戏 · Narrative text game

**核心体验 / Core Experience**
玩家与山的对话。山有自己的节奏，玩家学会倾听。
A dialogue between the player and the mountain. The mountain has its own rhythm; the player learns to listen.

**视角 / Perspective**
第二人称 · Second person（"你" / "you"）

**技术规格 / Tech**
单文件 HTML + CSS + Vanilla JavaScript，零依赖，约 1100 行，~50KB

**语言 / Language**
中英双语，任意时刻可切换，当前幕全文同步翻译

**风格 / Visual Style**
SVG 极简线条插画
- 山：三角轮廓 + 双内脊线 + 山顶小圆圈，暖灰色系
- 小人：圆头 + 身体 + 四肢，五种姿态（站/攀/坐/触/悬），关节处圆点
- 星星：twinkle 动画，清晨与夜晚各一套
- 流星：meteor-fly 动画（opacity + translate，13/17/21s 随机间隔，animation-fill-mode: backwards 防静态线），第六幕 + 结局二三
- 天气：风线（gentle/strong 两套动画）、迷雾上涌（mist-rise / mist-rise-b，feGaussianBlur 软边缘，4 层错开节奏）、松石颤抖
- 叙事文字：serif 字体，大留白，状态提示极淡极小
- 画布：SVG viewBox 320×210px，显示区域 320px 固定宽

---

## 二、核心循环 · Core Loop

```
山发出信号 → 玩家感知 → 玩家用身体回应 → 叙事结果 + 状态变化 → 进入下一幕
                                                            ↓
                                               六幕后 → 状态计算 → 结局触发
```

**设计原则 / Design Principles**
- 选择没有绝对对错，只有不同的哲学
- 状态值全程隐藏，只通过叙事文字感受后果
- 山不配合急迫；选 C 系列（冲动行动）通常消耗体力但有其哲学
- 每幕动静交替：静→动→内→静→深→暗→（结局）
- 信号句（signal）是每幕字数最少的一行

---

## 三、结构：六幕 + 三结局 · Structure: Six Acts + Three Endings

> **V1 → V2 演变**：原设计为七幕（最后一幕为"月光 · 风线变化"的过渡幕），实装时合并为六幕直接进入结局。结局本身承担了"抵达"的叙事功能。

```
第一幕   第二幕   第三幕   第四幕   第五幕   第六幕
山脚     岩壁     迷雾     休息台   山的记忆  暗夜段
相遇     倾听     失去     停顿     相认     穿越
静        动       内       静       深       暗
                                              ↓
                                    ┌─────────────────┐
                                    │  状态计算         │
                                    │  stamina / focus  │
                                    │  instinct         │
                                    └────────┬────────┘
                               ┌─────────────┼──────────────┐
                           结局一            结局二          结局三
                           登顶             撤退            坠落与重来
                           The Summit       The Return      The Fall
```

---

## 四、状态系统 · State System

> **V1 → V2 演变**：V1 使用「与山同频/时机/耐心」等抽象变量，实装时简化为三个有明确语义的变量。timing/patience/sync 代码中保留但不驱动结局。

| 变量 | 初始值 | 含义 | 结局影响 |
|---|---|---|---|
| `stamina` 体力 | 10 | 体能余量，每幕选完 -1（隐性） | **决定性**：归零 → 结局三 |
| `focus` 专注 | 0 | 专注度积累，可正可负 | 需 ≥ 0 且参与阈值 |
| `instinct` 直觉 | 0 | 直觉积累，只增不减 | 参与阈值 |

**结局触发公式**
```
体力 ≤ 0                              → 结局三：坠落与重来
体力 > 0  &&  focus ≥ 0  &&  focus + instinct ≥ 8  → 结局一：登顶
体力 > 0  &&  其余                    → 结局二：撤退
```

**典型路径参考（全选 A）**
六幕结束后：stamina=7，focus=4，instinct=5 → focus+instinct=9 ≥ 8 → **结局一**

---

## 五、完整选项数值表 · Choice Values

| 幕 | 选项 | focus | stamina | instinct | 备注 |
|---|---|---|---|---|---|
| I | A | +2 | — | — | 倾听 |
| I | B | +1 | — | — | 读路线 |
| I | C | — | -1 | +1 | 直接冲 |
| II | A | +1 | — | +1 | 贴近岩壁 |
| II | B | +1 | — | — | 等风 |
| II | C | — | -2 | +1 | 冲刺 |
| III | A | — | — | +2 | 信任身体 |
| III | B | +1 | — | — | 等雾散 |
| III | C | -1 | -1 | +1 | 往回看 |
| IV | A | — | +2 | +1 | 坐下休息 |
| IV | B | -1 | -1 | — | 往上看 |
| IV | C | +1 | — | +1 | 问为什么 |
| V | A | — | — | +1 | 想象前人 |
| V | B | -1 | — | — | 想留痕迹 |
| V | C | +1 | — | — | 不想继续 |
| VI | A | +2 | +1 | — | 看星星 |
| VI | B | — | — | +2 | 借黑暗 |
| VI | C | +1 | -1 | +1 | 害怕但继续 |
| *隐性* | — | — | -1/幕 | — | 每幕选完自动扣 |

---

## 六、七幕叙事全文 · Full Narrative

*（与 Version 1.0 内容一致，此处不再重复。请参见上方 V1 各幕叙事。）*

**V2 新增：各幕 signal 句**

| 幕 | 中文 signal | English signal |
|---|---|---|
| I | 风从左边来。| Wind comes from the left. |
| II | 山在说话。你听到了吗？| The mountain is speaking. Are you listening? |
| III | 山沉默。| The mountain is silent. |
| IV | 往上还有多远，你不知道。| How much further, you cannot tell. |
| V | 山比你更古老。它见过无数个你。| The mountain is older than you. It has seen countless versions of you. |
| VI | 然后你抬起头，看见了星星。| Then you look up, and see the stars. |

---

## 七、三个结局详述 · Three Endings

### 结局一：登顶 · Ending I : The Summit
**触发条件**：体力 > 0，focus ≥ 0，focus + instinct ≥ 8

**画面**
深色夜空背景（body.night），`MOUNTAIN_SUMMIT`（无脊线），山顶站立小人（`#c8c4bc`）。

月光三层漫射：
1. `radialGradient` 从月亮位置（280,18）向全场扩散（r=230），整个天空右上方微亮
2. 月亮本体：软填色圆（`#ddd8c4` opacity=0.38）+ 轮廓描边 + 三层同心晕圈（r=10/20/32，opacity 递减）
3. 山顶受光面：三层叠加圆（r=10/20/32，opacity=0.09/0.06/0.04）

五颗星星（twinkle 动画）。无任何 `<line>` 月光元素。

**叙事**
```
你站在顶上。
风从四面来，但已经不再是阻力。
山比你想象的更安静。
```
*你与山同频。专注与直觉，都在。*

---

### 结局二：撤退 · Ending II : The Return
**触发条件**：体力 > 0，其余

**画面**
深色夜空背景，`MOUNTAIN_SUMMIT`（无脊线），小人站在山腰（约 65% 高，`#b0acaa`）。两侧有斜向风雨线（约 30° 倾角，密度适中）。下山路径虚线可见。

**叙事**
```
你转身了。
不是失败——是另一种听见。
山还在，你也还在。
```
*放弃抗达的执念，倾听身体，这是山教给你的一课。*

---

### 结局三：坠落与重来 · Ending III : The Fall and the Return
**触发条件**：体力 ≤ 0

**画面**
深色夜空背景（body.night），`MOUNTAIN_SUMMIT`（无脊线，无峰顶圆圈——避免与锚点产生视觉混淆），五颗星星。山左坡近顶处有岩钉锚点（圆圈+斜线，cx=153,cy=36），绳子从锚点以贝塞尔弧线弯向小人侧方延伸至脚下（物理感：坠落后绳子张紧的弧度）。小人悬挂姿态（hang pose，`#b0acaa`），臂展，双腿垂下。

**叙事**
```
绳子接住了你。
你悬在半空，山壁就在眼前。
还没结束。
```
*山还在，你还在，或许下一次，你还会再来。*

---

## 八、画面与技术规格 · Visual & Technical Specs

**SVG 小人姿态 · Climber Poses**

| 姿态 | 使用场景 | 特征 |
|---|---|---|
| `stand` | 山脚（I）、结局一、结局二 | 站立，手臂自然垂，双腿分开 |
| `climb` | 岩壁（II）、迷雾（III）、暗夜（VI） | 一臂上举，腿部交错 |
| `sit` | 休息台（IV） | 身体短缩，双腿向右，背靠壁 |
| `touch` | 山的记忆（V） | 左臂水平伸出触壁，左手圆点放大 |
| `hang` | 结局三 | 身体垂直，双臂展开，双腿悬垂 |

颜色默认 `#6a6560`（浅色背景）；深色背景用 `#b0acaa` 或 `#c8c4bc`

**山体 SVG 资产 · Mountain Assets**

| 资产 | 包含内容 | 使用场景 |
|---|---|---|
| `MOUNTAIN_BASE` | 山型填色 + 轮廓线 + **脊线两条** + **峰顶小圆圈** + 地面线 | 第一～六幕（过程感，白天/夜晚均可） |
| `MOUNTAIN_FAINT` | 同上但全局降低 opacity（雾气版） | 第三幕（迷雾地带） |
| `MOUNTAIN_SUMMIT` | 山型填色 + 轮廓线 + 地面线，**无脊线，无峰顶圆圈** | **三个结局**（定格感，深色背景下脊线读作缆绳） |

**幕间视觉状态表 · Scene Visual States**

| 幕 | 背景 | 特效 | 小人位置 |
|---|---|---|---|
| I | 浅色（#fafaf8） | 星星 twinkle，风线 gentle | cx=143, cy=158（山脚）|
| II | 浅色 | 风线 strong，松石颤抖 | cx=107, cy=128（33%）|
| III | 浅色 | 山轮廓 opacity 降低，四层模糊雾气（feGaussianBlur）上涌动画（mist-rise / mist-rise-b） | cx=118, cy=100（52%）|
| IV | 浅色 | 无动效，最安静 | cx=127, cy=80（65%，sit）|
| V | 浅色 | 岩壁刻痕细线 | cx=132, cy=68（75%，touch）|
| VI | 深色（body.night） | 星星重现（冷色调），流星划过（meteor-fly 动画，三条，随机间隔） | cx=137, cy=57（81%）|
| 结局一 | 深色 | 月光漫射 + 填色月亮 + 同心晕圈 + 山顶受光 + 星星 | cx=160, cy=14（峰顶）|
| 结局二 | 深色 | 风雨斜线 12 条 + 流星（2条，中央天空）| cx=127, cy=80（山腰）|
| 结局三 | 深色 | 星星 + 流星（3条）+ 岩钉锚点 + 弧线绳子 | cx=130, cy=52（78%）|

**排版 / Typography**
- 叙事段落：serif，14px，行距 1.8，最大宽 340px
- signal 句：斜体，12px，淡色，letter-spacing 0.03em
- 选择按钮：无衬线，13px，细边框
- 状态提示：11px，极淡（只在折叠「查看详情」里完整显示）

**暗夜模式 / Night Mode**（body.night）
- 背景 `#0e1117`，文字 `#ddd8d0`
- 须明确覆盖 `body.night #narrative p { color: #e8e4dc }` 否则继承失效
- 六幕结束 → 进入任一结局：`classList.add('night')`
- 重新开始 → `renderAct(1)` 中 `toggle('night', n===6)` 自动移除

---

## 九、已知演变与设计决策备忘 · Design Decisions Log

| 决策 | 起始方案 | 当前实装 | 原因 |
|---|---|---|---|
| 幕数 | 七幕（含"月光过渡幕"） | 六幕 + 三结局 | 结局本身承担抵达叙事，第七幕冗余 |
| 视觉风格 | "极简 ASCII" | SVG 线条插画 | ASCII 太简陋，SVG 在保持极简的同时有更好的空间感 |
| 状态变量 | 同频/时机/耐心 | focus/stamina/instinct | 语义更直觉，触发公式更清晰 |
| 结局背景 | V1 未明确（月光暗示浅色） | 三个结局均深色（body.night） | 接续第六幕夜晚氛围，逻辑连贯 |
| 月光呈现（第一轮） | 面积光柱 polygon | 细线 stroke-width 0.7，opacity 0.28 | 低透明度白色面积块在深色背景上反效果（混合后看起来像阴影而非光） |
| 月光呈现（第二轮，终） | 细线（视觉上读成绳子） | radialGradient 漫射 + 填色月亮 + 同心晕圈 | **线有起点终点，是物体；光是漫射的、无边界的。**细线在深色背景下依然读成绳子，必须用扩散方式表达光 |
| 迷雾表现（升级后） | 纯色矩形横向漂移（边缘硬，无雾感） | feGaussianBlur 软化边缘 + 上涌关键帧（translateY 从低到高，opacity 随之变化） | 雾不是色块；它有边缘的模糊、有从地面涌上来的方向感。叙事说「雾涌上来了」，动画必须贴合这个方向 |
| 流星实现（fill-mode 修复） | delay 期间 SVG line 默认 opacity=1，出现静态线 | 加 animation-fill-mode: backwards，delay 期间强制应用 0% 帧 | CSS animation delay 期间不自动应用起始关键帧，需显式声明 backwards 才能让元素在出场前保持不可见 |
| 结局山体资产 | 三个结局均用 MOUNTAIN_BASE | 三个结局改用 MOUNTAIN_SUMMIT（无脊线无峰圆） | 岩壁脊线在白天读作"纹理"，夜晚读作"缆绳"；结局是"定格"的语言，应去掉过程感线条 |
| 结局三绳子 | 直线穿过身体 | 贝塞尔弧线，从岩钉锚点绕过身体侧方 | 物理感：坠落后绳子张紧有弧度；锚点在左坡岩壁 (153,36) |
| `hang` 姿态身体线 | 基础模板竖向身体线 + 分支斜向身体线双重叠加 | 基础身体线改为 `pose !== 'hang'` 条件渲染，跳过竖向线 | `climber()` 基础模板对所有姿态均先画竖向身体线；`hang` 斜向身体线与其叠加导致头部以下多出一根短线；自定义躯干方向的姿态必须条件屏蔽基础线 |

---

*山与你 · The Mountain and You*
*Designed with Claude · 2026*
