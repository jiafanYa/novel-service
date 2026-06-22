# Novel Service — AI 中篇小说流水线

## 项目概述

从每日热点抓取到番茄小说发布的全自动中篇小说生产线。每篇小说 ≥3 个反转、≥20,000 字，经过严格编辑审查。

## Skills 体系（8个）

| # | Skill | 定位 | 核心职责 |
|---|-------|------|----------|
| 1 | **short-story-pipeline** | 流程编排 | Phase 0(热点)→1(Architect)→2(Creator)→3(Workshop)→4(Editor)→5(Cover+Publish)→6(汇总) |
| 2 | **novel-architect** | 搭框架 | 交互式访谈构建概念/人物/分章大纲/反转矩阵 |
| 3 | **novel-creator** | 写初稿 | 基于框架逐章写作，每章 3000-3500 字 |
| 4 | **fiction-workshop** | 打磨修改 | 结构编辑→文笔润色→连续性检查 |
| 5 | **fiction-editor** | 审查打回 | 四维审查（实名/逻辑/AI痕迹/语句），最多 3 轮打回 |
| 6 | **book-cover-design** | 封面设计 | 根据类型匹配风格，生成 AI 绘图 prompt |
| 7 | **publish-to-fanqie** | 番茄发布 | 章节拆分/元数据/敏感自查/发布包 |
| 8 | **novel-control-station** | 长篇控制台 | 马拉松模式/benchmark/风格模块（长篇专用） |

## 流水线架构

```
Phase 0: WebSearch 抓取热点 → 生成 3 个主题 → 用户确认
    ↓
Phase 1: ARCHITECT → 01-concept / 02-characters / 03-outline / 04-reversals
    ↓
Phase 2: CREATOR → 05-draft.md（逐章 ≥20,000 字）
    ↓
Phase 3: WORKSHOP → 06-final.md（结构/文笔/连续性三 pass）
    ↓
Phase 4: EDITOR → review-round-N.md（四维审查，通过则签署）
    ↓
Phase 5: COVER + PUBLISH → 封面 design + 番茄发布包
    ↓
Phase 6: 输出汇总 README
```

## 核心规范

- 每篇 ≥3 反转，反转必须：伏笔→误导→揭示→后果
- ≥20,000 字，6-8 章
- 输出：`outputs/YYYY-MM-DD/<story-slug>/`
- 禁止真实国家/地区/公司/品牌/地标
- 正文不含灵感来源行、章节标题、章节时间戳
- 人物名 2-3 字，英文术语首次加中文注释
- 编辑审查：🔴致命≥1 或 AI痕迹致命≥1 → 直接打回

## 已完成作品

### 《刻行最后一夜》— `outputs/2026-06-22/dingnei-last-night/`
- 8 章 26,000 字，3 反转，2 轮编辑审查通过
- 灵感：2026 年《置身钉内》离职长文事件
- 类型：都市职场 × 黑色幽默 × 科技惊悚
- 架空世界：刻行/瀚海/临州/南屿/镜湖/青芦

## 快捷指令

| 指令 | 行为 |
|------|------|
| `/pipeline` | 完整执行 Phase 0→6 |
| `/pipeline --theme 悬疑` | 限定主题方向 |
| "/pipeline --resume <日期>" | 恢复未完成流水线 |
