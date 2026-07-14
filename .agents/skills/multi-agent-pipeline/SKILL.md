---
name: multi-agent-pipeline
description: |
  Multi-agent parallel novel production pipeline. Replaces single-session sequential execution
  with dedicated sub-agents spawned per story per phase. 3 stories can be processed in parallel
  through Architect → Creator → Workshop → Validator → Editor phases.
  Features deterministic pre-validation (11 rules, zero LLM cost), 33-dimension hardened audit,
  and per-book customizable rules.

  TRIGGERS:
  - "/pipeline --multi-agent"
  - "/pipeline --parallel"
  - "multi-agent pipeline"
  - "并行流水线"
  - "用多agent模式写小说"
  - Called by short-story-pipeline when --multi-agent flag is detected
---

# Multi-Agent Pipeline — 多 Agent 并行流水线

用专用 sub-agent 并行执行小说创作流水线。每篇小说在每个 Phase 有独立的 Agent 实例，3 篇可同时推进。

## 核心架构

```
Phase 0: [主会话] WebSearch 热点 + 用户确认（仅此处需交互）
    ↓
Phase 1: [并行] ArchitectAgent-1 / ArchitectAgent-2 / ArchitectAgent-3
    ↓  (三篇同时生成框架)
Phase 2: [并行] CreatorAgent-1 / CreatorAgent-2 / CreatorAgent-3
    ↓  (三篇同时逐章写作)
Phase 3: [并行] WorkshopAgent-1 / WorkshopAgent-2 / WorkshopAgent-3
    ↓  (三篇同时打磨)
Phase 3.5: [并行] ValidatorAgent-1 / ValidatorAgent-2 / ValidatorAgent-3
    ↓  (确定性机械校验，零 LLM 成本)
Phase 4: [并行] EditorAgent-1 / EditorAgent-2 / EditorAgent-3
    ↓  (33 维审计 + 加固修订循环，temp=0)
Phase 5: [并行] CoverAgent + PublishAgent ×3
    ↓
Phase 6: [主会话] 汇总报告
```

## 与传统流水线的对比

| | 传统 `/pipeline` | `/pipeline --multi-agent` |
|---|---|---|
| 执行模式 | 单会话顺序角色切换 | 多 sub-agent 并行 |
| 3 篇处理 | 串行（篇1→篇2→篇3） | 并行（3 Agent 同时） |
| 上下文窗口 | 所有 Phase 共享 | 每个 Phase 独立 Agent 上下文 |
| 失败隔离 | 一篇失败可能影响后续 | 单 Agent 失败不影响其他篇 |
| 确定性校验 | 无 | 11 条机械规则预检 |
| 审计一致性 | 依赖单会话稳定性 | temp=0 保证每次相同 |
| 修订循环 | 简单打回-重审 | 加固循环 + AI 痕迹比较 |

---

## 执行流程

### Phase 0：热点抓取 + 主题生成（主会话）

与 `short-story-pipeline` Phase 0 完全一致：
1. WebSearch 多维度抓取当日热点
2. 生成 3 个故事主题
3. 用户确认（唯一交互点）

完成后写 `outputs/YYYY-MM-DD/README.md`。

---

### Phase 1：并行架构（3 个 sub-agent）

为 3 个主题各 spawn 一个 `novel-architect` sub-agent：

```
Agent: "novel-architect"
Input: topic=<主题1>, genre=<类型1>, outputDir=<dir1>
Mode: non-interactive, isolation: none (shared filesystem)

Agent: "novel-architect"
Input: topic=<主题2>, genre=<类型2>, outputDir=<dir2>

Agent: "novel-architect"
Input: topic=<主题3>, genre=<类型3>, outputDir=<dir3>
```

每个 Agent 写入 4 个文件：`01-concept.md` / `02-characters.md` / `03-outline.md` / `04-reversals.md`

**等待全部 3 个完成**后进入 Phase 2。如果某一篇的 Agent 失败，记录错误到 checkpoint，其他两篇继续。

---

### Phase 2：并行写作（3 个 sub-agent）

为 3 篇小说各 spawn 一个 `novel-creator` sub-agent：

```
Agent: "novel-creator"
Input: readDir=<dir1>, outputFile=<dir1>/05-draft.md
Mode: non-interactive, sequential chapter writing

Agent: "novel-creator"
Input: readDir=<dir2>, outputFile=<dir2>/05-draft.md

Agent: "novel-creator"
Input: readDir=<dir3>, outputFile=<dir3>/05-draft.md
```

每个 Agent 逐章写出 ≥20,000 字初稿。

---

### Phase 3：并行打磨（3 个 sub-agent）

为 3 篇初稿各 spawn 一个 `fiction-workshop` sub-agent：

```
Agent: "fiction-workshop"
Input: draft=<dir1>/05-draft.md, output=<dir1>/06-final.md
Mode: 4-pass (结构编辑 → 文笔润色 → 连续性检查 → 终稿输出)

Agent: "fiction-workshop"
... (x3)
```

---

### Phase 3.5：并行确定性校验（3 个 sub-agent）

为 3 篇终稿各 spawn 一个 `novel-validator` sub-agent：

```
Agent: "novel-validator"
Input: manuscript=<dir>/06-final.md, bookRules=<dir>/book_rules.md (optional)
Output: <dir>/validator-report.md

... (x3)
```

这是机械规则检查，零 LLM 审计成本。只计数和匹配。

**处理逻辑**：
- ✅ 通过：进入 Phase 4
- ❌ 不通过：标记到 checkpoint，尝试自动 spot-fix 后重新校验（最多 2 轮）。仍不通过 → 标记错误，通知用户该篇需人工关注。

---

### Phase 4：并行编辑审查（3 个 sub-agent）

为 3 篇通过校验的稿件各 spawn 一个 `fiction-editor` sub-agent：

```
Agent: "fiction-editor"
Input: manuscript=<dir>/06-final.md, validatorReport=<dir>/validator-report.md,
       bookRules=<dir>/book_rules.md (optional), parentCanon=<dir>/parent_canon.md (optional)
Output: <dir>/review-round-N.md
Mode: temperature=0, 33-dimension audit, hardened revision loop (max 3 cycles)
```

每个 Agent 内部执行加固审计-修订循环。

**裁决**：
- ✅ 通过：签署 `review-round-N.md`（结论：✅ 通过）
- ❌ ≤3 轮仍未通过：保留最后一轮报告，标记错误，该篇暂停

---

### Phase 5：并行封面 + 发布（每组 2 个 sub-agent）

对每篇通过审查的小说，并行 spawn 封面设计和发布打包：

```
每篇：
  Agent: "book-cover-design" + Agent: "publish-to-fanqie"
  (2 个 Agent 可同时运行，它们不互相依赖——封面 prompt 写入 publish/ 目录)
```

输出到 `publish/` 目录。

---

### Phase 6：汇总报告（主会话）

更新 `outputs/YYYY-MM-DD/README.md`，写入各篇状态和产出清单。

---

## Checkpoint 系统

每篇小说目录写入 `checkpoint.json`：

```json
{
  "pipelineMode": "multi-agent",
  "storySlug": "story-name",
  "currentPhase": 3,
  "phaseStatus": {
    "phase0": "completed",
    "phase1": "completed",
    "phase2": "completed",
    "phase3": "in_progress",
    "phase3.5": "pending",
    "phase4": "pending",
    "phase5": "pending",
    "phase6": "pending"
  },
  "agents": {
    "architect-agent": { "status": "completed", "startedAt": "...", "completedAt": "..." },
    "creator-agent": { "status": "completed" },
    "workshop-agent": { "status": "in_progress" },
    "validator-agent": { "status": "pending" },
    "editor-agent": { "status": "pending" }
  },
  "rejectionRounds": 0,
  "validatorResult": null,
  "lastUpdated": "2026-07-14T14:30:00Z",
  "errors": []
}
```

多个 Agent 的 checkpoint 由主会话统一管理。

---

## 错误处理

### Agent 失败

| 场景 | 处理 |
|------|------|
| Phase 1 某篇 Agent 失败 | 其余两篇继续；失败篇重试 1 次；仍失败 → 标记 `errors[]`，用户可 `/pipeline --retry-agent` 单独恢复 |
| Phase 2/3 某篇 Agent 失败 | 同上 |
| Phase 3.5 校验不通过 ≥2 轮 | 标记 `errors[]`，记录 validator 报告，用户决定是否人工修复 |
| Phase 4 编辑 ≥3 轮不通过 | 保留 `review-round-3.md`，标记 `errors[]`，该篇暂停发布 |
| Phase 5 发布失败 | 从 `06-final.md` 重试 1 次 |

### 断点恢复

```bash
/pipeline --resume 2026-07-14          # 恢复当日全部未完成的小说
/pipeline --resume 2026-07-14/story-1   # 恢复特定小说
/pipeline --retry-agent architect-1     # 单独重试某个失败的 Agent
```

恢复逻辑：读取 `checkpoint.json` → 找到第一个 `"pending"` 或 `"failed"` 的 phase/agent → 从该位置继续。

---

## 输出结构

与传统流水线完全兼容：

```
outputs/YYYY-MM-DD/
├── README.md
├── <story-1-slug>/
│   ├── checkpoint.json            # 含 multi-agent 模式字段
│   ├── book_rules.md              # 可选逐书规则
│   ├── 01-concept.md ~ 04-reversals.md
│   ├── 05-draft.md
│   ├── 06-final.md
│   ├── validator-report.md        # 新增：确定性校验报告
│   ├── review-round-N.md
│   └── publish/
└── ...
```

---

## 快捷指令

| 指令 | 行为 |
|------|------|
| `/pipeline --multi-agent` | 完整执行多 Agent 并行流水线 Phase 0→6 |
| `/pipeline --multi-agent --theme 悬疑` | 限定主题方向 |
| `/pipeline --multi-agent --story-count 5` | 生成 5 篇 |
| `/pipeline --multi-agent --skip-phase 0` | 跳过热点抓取 |
| `/pipeline --resume <date>` | 恢复断点（自动检测 multi-agent 模式） |
| `/pipeline --retry-agent <agent-id>` | 重试失败的单个 Agent |
| `/validator --slug <slug>` | 独立运行确定性校验 |
| `/validator --batch <date>` | 批量校验某日全部稿件 |

---

## 硬性规则

### 必须做
- Phase 0 和 Phase 6 在主会话执行（需要汇总上下文）
- Phase 1-5 使用 sub-agent 委托，不做角色切换
- Phase 1/2/3 的 3 个 Agent 并行 spawn
- 每个 Agent 写 checkpoint 更新
- Agent 失败不阻塞其他 Agent
- 输出格式与传统流水线完全兼容

### 禁止做
- 在主会话中角色切换执行 Phase 1-5（那等于没做多 Agent）
- 串行执行 3 篇小说（除非用户指定 `--story-count 1`）
- 跳过 Phase 3.5 的确定性校验
- 跳过 Phase 4 的加固修订循环
- 修改 `novel-architect` / `novel-creator` / `fiction-workshop` 的 SKILL.md（它们不需要知道自己是 sub-agent）
