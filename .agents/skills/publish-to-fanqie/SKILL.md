---
name: publish-to-fanqie
description: |
  将审核通过的小说终稿自动发布到番茄小说平台。
  处理格式转换、章节拆分、元数据生成，生成符合番茄小说要求的发布文件。

  TRIGGERS:
  - "发布到番茄" / "publish to fanqie"
  - "上传小说" / "发布小说"
  - Fiction Editor 通过后自动触发
  - 任何将终稿发布到平台的请求
---

# 发布到番茄小说 (Publish to Fanqie)

将 Fiction Editor 审核通过的小说终稿，转换为符合番茄小说平台规范的发布包。

## 前置条件

- 小说必须通过 Fiction Editor 审查（✅ 通过）
- `06-final.md` 必须存在且包含完整正文
- `01-concept.md` 存在（用于提取书籍元数据）

## 番茄小说平台规范

### 书籍信息要求

| 字段 | 要求 | 来源 |
|------|------|------|
| 书名 | 5-15字，不含敏感词 | `01-concept.md` |
| 笔名 | 作者名 | 用户提供或默认"幽素" |
| 简介 | 50-200字，含看点+悬念 | 基于 concept + outline 生成 |
| 标签/分类 | 男频/女频 + 一级分类 + 二级分类 | 根据故事类型推断 |
| 封面 | 3:4比例，建议750×1000px | 生成封面prompt或使用默认 |

### 章节发布规范

| 规则 | 说明 |
|------|------|
| 每章字数 | 番茄推荐 2000-3500 字/章（手机端阅读体验最优） |
| 章节拆分 | 如终稿章节超过3500字，需进一步拆分 |
| 章节标题 | 必须包含，不建议纯数字（增加点击率） |
| 首章要求 | 前500字内必须出现冲突或悬念（番茄的"黄金500字"规则） |
| 日更建议 | 新书期建议日更4000+字（约2章） |

### 敏感内容规避

| 禁止类型 | 具体内容 |
|----------|----------|
| 政治敏感 | 影射真实政治事件/人物、对国家政策的负面描写 |
| 色情内容 | 露骨性描写、低俗暗示 |
| 暴力血腥 | 过度残忍的暴力细节描写 |
| 价值观 | 美化犯罪、鼓励自杀、宣扬毒品 |

---

## 发布流程

### Step 1：终稿拆分与适配

1. 读取 `06-final.md`
2. 检查每章字数：
   - ≤3500字 → 保留原章
   - >3500字 → 在自然断点处拆分为A/B两章
3. 检查首章前500字是否包含冲突/悬念：
   - 如不足 → 从后续内容前置一小段制造悬念的段落作为"引子"
4. 输出到 `publish/chapters/` 目录，文件名格式：`第N章-标题.md`

### Step 2：生成书籍元数据

创建 `publish/book-info.json`：

```json
{
  "title": "钉内最后一夜",
  "author": "幽素",
  "intro": "离职前夜，她亲手开发的AI考勤系统把全公司高管的秘密推送到她电脑上——她发现自己不是偶然的信息接收者，而是一盘权力棋局中被精心安放的棋子。一个关于职场、算法与自我救赎的故事。",
  "category": {
    "gender": "女频",
    "main": "都市",
    "sub": "职场"
  },
  "tags": ["职场", "反内卷", "AI", "悬疑", "女性成长"],
  "wordCount": 26000,
  "chapterCount": 8,
  "updatePlan": "日更2章",
  "targetAudience": "关注职场议题的都市白领、对AI与人性关系感兴趣的读者",
  "sellingPoints": [
    "真实职场热点改编——《置身钉内》离职长文后的思考",
    "三重复仇式反转——每个反转都让你重新理解前面的故事",
    "AI考勤系统的创造者vs使用者——当你的产品成为枷锁"
  ]
}
```

### Step 3：生成章节索引

创建 `publish/chapters/index.json`：

```json
[
  {"chapter": 1, "title": "19:00 — 空楼", "file": "第1章-空楼.md", "words": 3200},
  {"chapter": 2, "title": "20:30 — 暗门", "file": "第2章-暗门.md", "words": 3300},
  ...
]
```

### Step 4：生成发布摘要

创建 `publish/README.md`，供人工发布时参考：

```markdown
# 《钉内最后一夜》发布包

## 发布平台
番茄小说 (fanqie novels)

## 书籍信息
[book-info.json 内容的人类可读版]

## 发布检查清单
- [ ] 书名无敏感词
- [ ] 简介50-200字
- [ ] 标签选择正确
- [ ] 封面已上传（3:4）
- [ ] 首章前500字含冲突/悬念
- [ ] 所有章节已上传
- [ ] 更新计划已设置

## 首章预告（用于APP内简介区）
[首章前200字摘录]
```

### Step 5：封面生成提示词（可选）

根据故事内容生成封面prompt：

```markdown
## 封面设计提示词

**风格**：都市、冷色调、科技感
**关键词**：深夜办公室、电脑屏幕的冷光、女性背影、城市夜景、孤独、觉醒
**参考prompt**（可输入Midjourney/Stable Diffusion）：
"A young woman sitting alone in a dark modern office at midnight, blue light from a computer screen illuminating her face, city lights visible through floor-to-ceiling windows, moody atmosphere, photorealistic, 3:4 aspect ratio, cold color palette with one warm accent --ar 3:4"
```

### Step 6：敏感内容自查

对全文进行敏感词扫描：

| 检查项 | 状态 |
|--------|------|
| 政治敏感词 | 无 ✅ |
| 色情擦边 | 无 ✅ |
| 暴力描写 | 无 ✅ |
| 价值观问题 | 无 ✅ |

> ⚠️ 如自查发现敏感内容，必须在发布前修改。

---

## 输出目录结构

```
outputs/YYYY-MM-DD/<story-slug>/publish/
├── README.md              # 发布摘要
├── book-info.json         # 书籍元数据
├── chapter-index.json     # 章节索引
├── cover-prompt.md        # 封面提示词
├── sensitivity-check.md   # 敏感内容自查报告
└── chapters/
    ├── 第1章-空楼.md
    ├── 第2章-暗门.md
    ├── ...
    └── 第8章-尾声.md
```

---

## 发布方式

番茄小说目前支持以下上传方式：

### 方式一：网页端手动上传（推荐）
1. 登录 [番茄作家后台](https://writer.fanqienovel.com/)
2. 创建新书 → 填写 book-info.json 中的信息
3. 逐章上传 `publish/chapters/` 中的文件
4. 设置更新计划

### 方式二：使用番茄开放API（如可用）
```bash
# 待番茄开放API后实现自动上传
```

当前默认使用方式一。Skill 生成完整发布包后，告知用户手动上传步骤。

---

## 与流水线的集成

```
Architect → Creator → Workshop → Fiction Editor → 📦 Publish to Fanqie
                                         │
                                    ✅ 通过后才触发
```

Publish to Fanqie 仅在 Fiction Editor 签署通过后执行。

---

## 硬性规则

- 未通过 Fiction Editor 审查的稿件不得发布
- 发布前必须完成敏感内容自查
- 发布包必须完整（章节、元数据、封面提示词）
- 所有文件使用 UTF-8 编码
- 发布目录独立于稿件目录（`publish/` vs 稿件根目录）
