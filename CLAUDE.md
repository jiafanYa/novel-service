# Novel Service — AI 中篇小说流水线

## 项目概述

从每日热点抓取到番茄小说发布的全自动中篇小说生产线。每篇小说 ≥3 个反转、≥20,000 字，经过严格编辑审查。

## Skills 体系（10个）

| # | Skill | 定位 | 核心职责 |
|---|-------|------|----------|
| 1 | **short-story-pipeline** | 流程编排（传统） | Phase 0(热点)→1(Architect)→2(Creator)→3(Workshop)→4(Editor)→5(Cover+Publish)→6(汇总) |
| 🆕 | **multi-agent-pipeline** | 流程编排（多Agent） | 并行 sub-agent 编排，3 篇同时推进，含确定性校验 + 加固审计循环 |
| 2 | **novel-architect** | 搭框架 | 非交互式，一次生成概念/人物/分章大纲/反转矩阵（轻量版） |
| 3 | **novel-creator** | 写初稿 | 基于框架逐章写作，3000-3500字/章，无RPG交互，无诗词题记 |
| 4 | **fiction-workshop** | 打磨修改 | 结构编辑→文笔润色→连续性检查 |
| 🆕 | **novel-validator** | 确定性校验 | 12 条机械规则预检（计数/匹配，零 LLM 成本），编辑审查的质量闸门 |
| 5 | **fiction-editor** | 审查打回 | 33维审计（temp=0）+ 加固修订循环（AI痕迹比较），最多 3 轮打回 |
| 6 | **book-cover-design** | 封面设计 | 根据类型匹配风格，生成 AI 绘图 prompt |
| 7 | **publish-to-fanqie** | 番茄发布 | 章节拆分/元数据/敏感自查/发布包 |
| 8 | **novel-control-station** | 长篇控制台 | 马拉松模式/benchmark/风格模块（长篇专用） |

## 流水线架构

### 传统模式（`/pipeline`，默认）

```
Phase 0: WebSearch 抓取热点 → 生成 3 个主题 → 用户确认（仅此处需交互）
    ↓
Phase 1: ARCHITECT → 01-concept / 02-characters / 03-outline / 04-reversals（非交互）
    ↓
Phase 2: CREATOR → 05-draft.md（逐章 ≥20,000 字，非交互，无RPG/诗词/分节）
    ↓
Phase 3: WORKSHOP → 06-final.md（结构/文笔/连续性三 pass）
    ↓
Phase 4: EDITOR → review-round-N.md（四维审查+格式合规，致命≥1直接打回，最多3轮）
    ↓
Phase 5: COVER + PUBLISH → 封面 design + 番茄发布包
    ↓
Phase 6: 输出汇总 README
```

### 多 Agent 模式（`/pipeline --multi-agent`，🆕）

```
Phase 0: [主会话] WebSearch 抓取热点 → 用户确认
    ↓
Phase 1-3: [并行 3 Agent × 3 Phase] Architect → Creator → Workshop
    (每篇独立 sub-agent，3 篇同时推进)
    ↓
Phase 3.5: [并行 3 Agent] novel-validator（12 条确定性规则，零 LLM 成本）
    ↓
Phase 4: [并行 3 Agent] fiction-editor（33 维审计 temp=0 + 加固修订循环）
    ↓
Phase 5: [并行 6 Agent] book-cover-design + publish-to-fanqie ×3 篇
    ↓
Phase 6: [主会话] 输出汇总 README
```

## 核心规范

- 每篇 ≥3 反转，反转必须：伏笔→误导→揭示→后果
- ≥20,000 字，6-8 章
- 输出：`outputs/YYYY-MM-DD/<story-slug>/`
- 禁止真实国家/地区/公司/品牌/地标（全部架空）
- 正文不含灵感来源行、章节标题、章节时间戳
- 禁止章内子标题（一二三 / ### 分节）
- 禁止诗词/歌词题记（章首章尾）
- 人物名 2-3 字，英文术语首次加中文注释
- 编辑审查：🔴致命≥1 或 AI痕迹致命≥1 → 直接打回，最多 3 轮
- 🆕 编辑审查含加固修订循环：每次修订后比较 AI 痕迹计数，痕迹增加则丢弃修订
- 🆕 确定性校验（novel-validator）：12 条机械规则预检（破折号/疲劳词/过渡词密度/试读截止线等），零 LLM 成本
- 🆕 逐书规则（book_rules.md）：每篇小说可选自定义禁忌模式、疲劳词表、额外审计维度
- 🆕 试读截止线：每篇 1 处 `<!-- 试读截止 -->` 标记，位置 ≥40% 全篇字数，必须落在最强钩子上
- 流水线支持断点恢复：每 Phase 写入 checkpoint.json（含多 Agent 状态追踪）

## 已完成作品

### 《刻行最后一夜》— `outputs/2026-06-22/dingnei-last-night/`
- 8 章 26,000 字，3 反转，2 轮编辑审查通过
- 灵感：2026 年《置身钉内》离职长文事件
- 类型：都市职场 × 黑色幽默 × 科技惊悚
- 架空世界：刻行/瀚海/临州/南屿/镜湖/青芦

## 快捷指令

| 指令 | 行为 |
|------|------|
| `/pipeline` | 传统模式：完整执行 Phase 0→6（单会话顺序） |
| `/pipeline --multi-agent` | 🆕 多 Agent 模式：并行 sub-agent 编排，3 篇同时推进 |
| `/pipeline --theme 悬疑` | 限定主题方向 |
| `/pipeline --resume <日期>` | 恢复某日未完成的流水线（自动检测执行模式） |
| `/pipeline --resume <日期>/<slug>` | 恢复特定某篇小说的流水线 |
| `/pipeline --retry-agent <id>` | 🆕 重试多 Agent 模式中失败的单个 Agent |
| `/pipeline --phase 1` | 仅执行 Phase 1（架构），不继续后续 |
| `/pipeline --edit-only` | 仅对已有 06-final.md 执行编辑审查 |
| `/validator --slug <slug>` | 🆕 对某篇小说运行确定性 12 条机械校验 |
| `/validator --batch <日期>` | 🆕 批量校验某日全部稿件 |
