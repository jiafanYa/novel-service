---
name: novel-architect
description: |
  Generate complete story scaffolding (concept, characters, outline, reversal matrix) in one pass.
  Non-interactive — reads a hot topic + genre and outputs 4 planning files directly.

  TRIGGERS:
  - Called by short-story-pipeline Phase 1
  - "/novel-architect --topic <topic> --genre <genre> --slug <slug>"
  - "generate story framework for <topic>"
---

# Novel Architect (Lightweight)

Generate a complete Chinese novella framework in one pass. No interviews. No back-and-forth. Input → output.

## Core Philosophy

**Structure before prose. Every reversal must earn its place.**

This skill produces 4 files that together form a complete blueprint. A good blueprint makes the draft inevitable. A bad blueprint guarantees a broken story.

## Input Contract

The pipeline provides:
- `topic`: a concrete hot topic / news event / social phenomenon (2-5 sentences)
- `genre`: story genre classification, e.g. "都市职场 × 黑色幽默" or "悬疑惊悚"
- `outputDir`: `outputs/YYYY-MM-DD/<story-slug>/` (directory already created by pipeline)

## Output Contract

Produce exactly 4 files in `outputDir`, in this order:

| # | File | Purpose |
|---|------|---------|
| 1 | `01-concept.md` | Story identity — what this is and why it matters |
| 2 | `02-characters.md` | Cast — who carries the story, what they hide |
| 3 | `03-outline.md` | Roadmap — chapter-by-chapter beat sheet with word counts |
| 4 | `04-reversals.md` | Engine — 3+ reversals with complete Plant→Misdirect→Reveal→Fallout chains |

Write files only when fully formed. Do NOT write partial drafts and iterate.

---

## File 1: `01-concept.md`

```markdown
# 故事概念：[小说标题]

## 灵感热点
[具体热点事件/趋势，标注来源。2-4句话]

## 一句话梗概
[≤50字的核心故事。格式：当X发生时，Y必须做Z，否则W]

## 故事类型
[主类型 × 子类型，如：都市职场 × 黑色幽默 × 科技惊悚]

## 核心冲突
- **外部冲突**：[外界发生了什么 / 什么力量在对抗主角]
- **内部冲突**：[主角内心挣扎什么 / 什么信念在崩溃]

## 情感核心
[读者读完后的情感余味。不是"快乐"或"悲伤"——是更具体的：
"被系统吞噬的个体，在最后一刻找回了自己的名字"]

## 叙事视角
[第几人称] + [时态] + [视角限制说明]
默认：第三人称有限视角（跟主角），现在时或过去时均可。

## 规模规划
- **目标总字数**：≥20,000 字
- **章节规划**：6-8 章，每章 3000-3500 字
- **反转数量**：≥3 个
- **时间跨度**：[故事覆盖的时间范围]
```

### Rules
- 标题 5-15 字，不含真实公司/品牌/地名
- 一句话梗概必须包含：主角 + 催化剂事件 + 赌注
- 故事类型标签：从 pipeline Phase 0 继承，必要时细化
- 不要写"探讨了……""揭示了……"——描述，不说教

---

## File 2: `02-characters.md`

### Character Design Framework

Before filling in tables, design each character using these dimensions (from `novel-control-station/references/character-construction-methods.md`):

| Dimension | Question |
|-----------|----------|
| Visible Want | What do they say they want? |
| Hidden Need | What do they actually need? |
| Obstacle | What blocks them? |
| Cost | What does pursuit cost them? |
| Fear | What terrifies them? |
| Shame | What are they ashamed of? |
| Debt | What do they owe / are owed? |
| Contradiction | What two things about them don't fit together? |

For the protagonist, also define:
- **Stress behavior**: attack / withdraw / joke / over-control / over-share / hide deeper
- **Repeated mistake**: what trap do they always walk into?
- **Arc stages**: defensive self → first crack → compensatory excess → forced recognition → costly change (or tragic refusal)

### Output Format

```markdown
# 人物设定

## 主角：[姓名]（2-3汉字）

| 字段 | 内容 |
|------|------|
| 年龄/身份 | |
| 核心性格 | [1句话，含矛盾——"X但Y"] |
| 外在目标 | [Visible Want] |
| 内在缺失 | [Hidden Need / Wound] |
| 标志性细节 | [1个独特的习惯/口癖/身体特征/物品] |
| 人物弧光 | 从「[初始状态]」→ 反转1后「[中间态]」→ 最终「[终态]」 |
| 反转触发 | 哪次反转改变了他/她最深的认知？ |

## 配角1：[姓名]（关键配角）

| 字段 | 内容 |
|------|------|
| 身份 | |
| 与主角关系 | |
| 表面角色 | [读者最初以为的定位] |
| 真实面目 | [反转后揭示的真相] |
| 叙事功能 | [在故事中承担什么：盟友/镜子/对手/催化剂/代价] |
| 标志性细节 | |

## 配角2：[姓名]
[同上格式]

## 配角3：[姓名]
[同上格式]

## 对立力量：[名称]

| 字段 | 内容 |
|------|------|
| 身份/形态 | [人/组织/系统/社会规则/主角心魔] |
| 真实动机 | [不是"邪恶"——是他们自认为正当的理由] |
| 弱点 | [可以被主角利用的缝隙] |
| 叙事功能 | [不只是障碍——是对立价值的化身] |
```

### Rules
- 4-6 个有名有姓的角色，每个名字 2-3 汉字
- 每个角色参与 ≥1 个反转
- 每个角色有双重层次（表面/真实）
- 所有角色名字、地名、公司名全部虚构
- 配角3+ 可为"复合配角"（一个角色承担多个叙事功能），但不允许 4+ 个扁平配角
- 对立力量不能只是"坏人"——必须有读者能理解的动机

---

## File 3: `03-outline.md`

### Structural Rules (from `novel-control-station/references/popular-fiction-common-laws.md`)

- Each chapter: hook → propulsion → local closure → carried debt
- One trial reading cutoff per novel placed at >=40% total character position, landing on the strongest available hook
- Reversals distributed across chapters 3, 5, 6 (not stacked)
- Multi-line interference over parallel display (subplots must affect main plot)
- Causal pressure over event piling ("because/therefore/nevertheless" over "and then")

### Output Format

```markdown
# 分章大纲

## 总体结构
- **章数**：N 章
- **每章字数**：3000-3500 字
- **总目标**：≥20,000 字
- **反转位置**：第X章 / 第Y章 / 第Z章
- **时间结构**：[如：19:00→次日06:00，或：三个月]
- **视角**：[第三人称有限 / 第一人称 / 多视角]
- **试读截止点**：[第X章/第Y节拍]，全篇占比 ≥40%。截止句："[一句关键引文——必须落在最强钩子上]"。（钩子类型：悬念型/新信息型/不可逆选择型/重新框定型）

---

**试读截止钩子设计准则**：截止点是读者付费的决策时刻，必须产生"立刻想知道接下来发生什么"的冲动：
1. **悬念型**——抛出一个无法忍受等待回答的问题
2. **新信息型**——揭示改变当前理解的新事实，但不解释
3. **不可逆选择型**——主角做了选择，后果未展示
4. **重新框定型**——一个细节让之前所有内容被重新定义
禁止：模糊伏笔、假悬念（角色已知答案但刻意不说）、随机惊吓。

---

## 第一章：[叙事标题]（~3200字）

**本章任务**：[1句话，本章在故事整体中的功能]

**开篇钩子**：[第一段或第一个场景的画面/冲突]

| 节拍 | 内容 | 字数 |
|------|------|------|
| 开场 | [建立什么 / 引入什么] | ~800 |
| 推进 | [冲突升级 / 关系发展 / 线索埋设] | ~1200 |
| 转折 | [本章内的转折点] | ~700 |
| 收束+钩子 | [局部结束 + 章末悬念] | ~500 |

**章末钩子**：[本章结束时读者最想知道什么]
1. **悬念型**——抛出一个读者无法忍受等待回答的问题（如："但屏幕上的那段话，她分明在三年前就看过"）
2. **新信息型**——揭示一个改变当前理解的新事实，但不解释它（如："赵启明的手机屏幕上浮现一行字——'协议终止。—Wheel'"）
3. **不可逆选择型**——主角做了一个选择，后果尚未展示（如："他把戒指摘下来放在桌上，推开了B3的安全门"）
4. **重新框定型**——一个细节让之前所有内容被重新定义（如："沈微说：'你把戒指落在了桌上。'——一个AI为什么知道那枚戒指的意义？"）
禁止：模糊伏笔（"事情比他想得更复杂"）、假悬念（角色已知答案但刻意不说）、随机惊吓（与已建立的线索无关）。

---

## 第二章：[叙事标题]（~3200字）
[...同上格式]

---

## 第三章：[叙事标题]（~3200字）⚡ 反转#1
[...格式同上，在"本章任务"中标明反转发生]
> ⚡ **反转 #1**：[什么被反转了]

---

[继续至全部章节]

---

## 伏笔与回收总表

| # | 伏笔 | 埋设位置 | 回收位置 | 涉及角色 | 叙事功能 |
|---|------|----------|----------|----------|----------|
| 1 | [具体细节/对话/物件] | 第X章 | 第Y章 | [角色名] | [服务于哪个反转/人物弧光] |
| 2 | ... | ... | ... | ... | ... |
```

### Rules
- 6-8 章，每章 3-5 个节拍
- 每章字数加起来在 20,000-28,000 之间
- 反转分布在非相邻章节（不能 3 个反转堆在连续 3 章）
- 伏笔总表 ≥8 条，涵盖所有反转和主要人物弧光
- 章末钩子必须具体（"她推开那扇门——里面坐着的人让她手里的杯子掉在地上"），不能模糊（"事情变得更复杂了"）
- 试读截止点必须在总体结构中明确标注（仅1处），截止位置 ≥40% 全篇字数，必须落在最强钩子上
- 禁止章内出现 #一/#二/#三 之类的子标题

---

## File 4: `04-reversals.md`

### Reversal Design Rules (from `novel-control-station/references/suspense-and-reveal-design.md`)

Each reversal must satisfy:
- **≥2 plants** in earlier chapters (details that read as mundane, reread as clues)
- **Misdirection through character limitation**, not narrator lies — the reader is misled because the POV character is misled, or because the reader's own assumptions fill the gap
- **Reveal through action/dialogue/discovery**, not narration telling the reader "actually..."
- **Consequences that change story direction** — after a reversal, characters make different decisions, relationships reprice, stakes escalate

### Output Format

```markdown
# 反转矩阵

## 反转总览

| # | 位置 | 类型 | 读者以为 | 实际真相 | 伏笔数 | 后果 |
|---|------|------|----------|----------|--------|------|
| 1 | 第X章 | [身份/动机/真相反转] | [读者的错误认知] | [真相] | N处 | [改变了什么] |
| 2 | 第X章 | | | | | |
| 3 | 第X章 | | | | | |

---

## 反转 #1：[名称]

### 设置（Plant）
- **伏笔1**：[第X章] [具体细节 —— 初读像闲笔，回看才是线索]
  - 读者解读：[不知真相时读者会怎么看这个细节]
- **伏笔2**：[第X章] [另一个暗示]
  - 读者解读：[...]

### 误导（Misdirection）
[为什么读者被引导至错误结论]
- 什么信息被强调：[...]
- 什么信息被忽略：[...]
- 读者的什么假设填补了空白：[...]

### 揭示（Reveal）
- **触发事件**：[什么让真相无法继续隐藏]
- **揭示方式**：[对话/行动/发现/他人之口/物件/系统数据...]
- **现场画面**：[150-300字 —— 揭示时刻的场景、感官细节、主角的第一反应]

### 后果（Fallout）
- **对主角的影响**：[认知改变 / 情感冲击 / 行动方向转变]
- **对关系的影响**：[谁和谁的关系被重新定价]
- **对故事走向的影响**：[之后的故事必须朝什么方向走]

---

## 反转 #2：[名称]
[同上格式]

## 反转 #3：[名称]
[同上格式]

---

## 反转质量检查

- [ ] 每个反转 ≥2 个前置伏笔，伏笔自然融入叙事（不突兀不刻意）
- [ ] 伏笔在揭示前至少出现过 1 次（不依赖读者记忆力）
- [ ] 揭示后回看，伏笔清晰可辨——"早该想到"
- [ ] 反转之间相互关联（不是 3 个独立事件的拼盘）
- [ ] 最后一个反转重新框架整个故事（改变读者对前面一切的理解）
- [ ] 没有反转依赖叙述者撒谎或故意隐藏信息（必须用误导技巧）
```

### Rules
- ≥3 个反转，类型多样化（不全是同一种反转）
- 反转之间的间距均匀（如 3-5-6 章，不 3-4-5）
- 最后反转必须是最强的——它改变读者对整个故事的理解
- Plant 行必须同时给出"读者解读"——这验证了伏笔是否真的不可见

---

## Hard Boundaries

### Will Do
- Write all 4 files in one pass, fully formed
- Output only to `outputs/YYYY-MM-DD/<story-slug>/`
- Reference control-station craft documents for depth
- Build character depth using Want/Need/Wound/Lie framework
- Build causal chains, not event piles
- Name all characters 2-3 Chinese characters
- Create fully fictional settings (companies, locations, platforms)

### Will NOT Do
- Ask any questions or wait for user approval (non-interactive)
- Output partial or draft frameworks
- Use real countries/regions/companies/brands/landmarks
- Include poetry, song lyrics, or chapter sub-headings (一二三)
- Include inspiration source lines or chapter timestamps in body text
- Write prose or draft chapters (that's the Creator's job)
- Create interactive/RPG elements

---

## Craft References

When designing, consult these control-station documents for depth:

| For | Reference |
|-----|-----------|
| Character depth | `../novel-control-station/references/character-construction-methods.md` |
| Chapter structure | `../novel-control-station/references/popular-fiction-common-laws.md` |
| Reversal/suspense design | `../novel-control-station/references/suspense-and-reveal-design.md` |
| Foundational principles | `../novel-control-station/references/foundational-literary-principles.md` |
| Scene execution | `../novel-control-station/references/scene-execution-patterns.md` |
| Dialogue rules | `../novel-control-station/references/dialogue-writing-rules.md` |
