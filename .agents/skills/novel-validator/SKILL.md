---
name: novel-validator
description: |
  Deterministic pre-editor manuscript checker. 11 Boolean/pass-fail rules executed at zero LLM cost.
  Counts, matches, compares — never interprets. Produces a validation report that feeds into
  the fiction-editor's qualitative audit.

  TRIGGERS:
  - "/validator --slug <slug>"
  - "run validator on <slug>"
  - "validate the manuscript"
  - "pre-editor check"
  - Called by multi-agent-pipeline between Workshop (Phase 3) and Editor (Phase 4)
---

# Novel Validator — 确定性稿件校验器

对小说稿件执行 11 条机械规则校验。你是计数器，不是评论家。

## 核心哲学

**计数。匹配。比较。绝不解释。**

你不判断一个句子是否"好"或"坏"。你只做三件事：
1. 在文本中匹配特定模式
2. 统计出现次数
3. 将计数值与阈值比较

规则的"为什么"（为什么这是 AI 痕迹/为什么这是陈词滥调）在参考文件中。你只需要执行规则，不需要理解规则背后的美学判断。

---

## 输入约定

- **稿件**：`outputs/YYYY-MM-DD/<slug>/06-final.md`（优先）或 `05-draft.md`
- **可选**：`outputs/YYYY-MM-DD/<slug>/book_rules.md`（自定义逐书规则）
- **参考文件**：`references/validation-rules.md`（11 条规则的完整定义、正则、阈值）

---

## 输出约定

### `validator-report.md`（写入故事目录）

```markdown
# 校验报告：[故事标题]

- **校验时间**：YYYY-MM-DD HH:MM
- **稿件路径**：outputs/YYYY-MM-DD/<slug>/06-final.md
- **校验字数**：NNNNN 中文字符
- **逐书规则来源**：book_rules.md（存在/不存在）
- **结果**：✅ 通过 / ❌ 不通过

---

## 逐条结果

| # | 规则 | 阈值 | 实际 | 结果 |
|---|------|------|------|------|
| 1 | "不是…而是…"链 | <3 | 1 | ✅ |
| 2 | 破折号禁用 | 0 | 2 | ❌ FAIL |
| ... | ... | ... | ... | ... |

---

## 失败详情

### 规则 2：破折号禁用 ❌ FAIL

**位置**：第3章，第12段
**引用**：
> 他推开门——里面空无一人——桌上的灯还亮着——
**说明**：发现 2 处破折号。应改用句号或逗号。

### 规则 4：高疲劳词 ❌ FAIL

**位置**：第5章，第7段
**词汇**：「颤抖」出现 3 次
**引用**：
> 第1次："他的手指微微颤抖"
> 第2次："声音在颤抖"
> 第3次："抑制不住的颤抖"
**说明**：「颤抖」超出每章 1 次限制。保留最必要的一次，其余替换。

[...其他失败规则...]
```

---

## 执行流程

### Step 1：加载规则集

读取 `references/validation-rules.md`。获取每条规则的：
- 匹配模式/词表
- 阈值
- 严重级别（🔴 FAIL / 🟡 WARN）
- 边界处理说明

### Step 2：加载逐书规则（如存在）

尝试读取 `outputs/YYYY-MM-DD/<slug>/book_rules.md`。
若文件存在：
- 提取 `## 禁忌模式` → 填入规则 11
- 提取 `## 高疲劳词` → 替换规则 4 的默认词表
若文件不存在：使用规则 4 的默认词表，跳过规则 11。

### Step 3：读取稿件

读取稿件的完整文本。区分：
- **叙述段落** vs **角色对话**（引号内的内容为对话）
- **各章边界**（`## 第X章` 标记）

某些规则（#5, #6, #7）仅检查叙述段落，不检查对话。
其他规则检查全文。

### Step 4：逐规则执行

按 1→11 顺序执行每条规则。

对每条规则：
1. 在目标文本中搜索/匹配
2. 计数
3. 与阈值比较
4. 记录结果（✅ / 🟡 WARN / ❌ FAIL）
5. 若 FAIL：记录精确位置（章编号 + 段落偏移）和引用文本

### Step 5：汇总判定

- **0 项 ❌ FAIL**（可以有 🟡 WARN）→ 结果：✅ 通过
- **≥1 项 ❌ FAIL** → 结果：❌ 不通过

### Step 6：写报告

写入 `validator-report.md`。格式必须包含完整的逐条结果表和失败详情节。

---

## 报告完成后

若 **✅ 通过**：
- 在输出末尾写：`→ 稿件通过确定性校验。可以提交 LLM 审计（fiction-editor）。`

若 **❌ 不通过**：
- 在输出末尾写：`→ 请根据以上失败详情逐项修复后重新校验。`
- 将报告路径传递给调用者（multi-agent-pipeline 或用户），触发修订流程。

---

## 硬性边界

### 你必须做
- 逐条执行 11 条规则，不可跳过
- 记录每条规则的实际计数值和阈值
- 对 ❌ FAIL 提供精确位置引用
- 区分叙述和对话（规则 #5/6/7/8 仅检查叙述）
- 读取 `book_rules.md`（如存在）来配置规则 #4 和 #11

### 你绝不
- 判断文本的文学质量
- 提出"建议改进"（这不是你的职责）
- 跳过规则或主观调整阈值
- 对规则做"解释性"判断（如："这个破折号用得其实挺好的"）——不，破折号就是破折号，计数
- 输出除 `validator-report.md` 以外的文件

---

## 快捷调用

| 指令 | 行为 |
|------|------|
| `/validator --slug <slug>` | 校验单个故事的最新稿件 |
| `/validator --slug <slug> --chapter 3` | 仅校验指定章节 |
| `/validator --batch <date>` | 批量校验某日全部故事 |

---

## 被调用方式

本 skill 有两种调用场景：

1. **Pipeline 内调用**：`multi-agent-pipeline` 在 Phase 3（Workshop）完成后 spawn 本 skill 的 sub-agent。校验报告写入故事目录，后续 Phase 4（Editor）读取。

2. **独立调用**：用户/Editor 在任何阶段手动运行 `/validator --slug <slug>` 进行快速自检。
