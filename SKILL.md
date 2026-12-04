---
name: gracker-article-reading-output
description: >-
  Use when reading an article and producing a Gracker-style output pack: save the original article to Obsidian, analyze its structure, prepare Gracker infographic content/prompt files, write an ~800 Chinese social-network post, and deliver a concise receipt with all Obsidian paths.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [gracker, article-reading, obsidian, infographic, social-writing, chinese]
    related_skills: [gracker-diagrams, gracker-resonance-writing, obsidian]
---

# Gracker 文章阅读与产出（旧约定 / 兼容）

> **默认入口已迁移到 `gracker/gracker-article-reading`。**  
> 新请求（含英文中译、按内容多图、英语学习式 Telegram 交付、目录 `文章阅读/`）请加载 `gracker-article-reading`。本 skill 保留为旧输出包路径与字段兼容参考。

## Overview

把一篇文章变成一套可复用、可发布、可追溯的 Gracker 输出包：原文完整留档、结构化阅读、Gracker 风格图文素材、社交网络文案，并把所有中间产物和最终产物落盘到 Obsidian。

这个 skill 的重点不是简单摘要，而是建立一条稳定流水线：**source → analysis → visual structure → infographic copy/prompt → social post → Obsidian index**。最终回复只给交付摘要，不把大段内容刷屏。

## When to Use

使用场景：

- 用户说“阅读下面这篇文章，然后生成 Gracker 风格图和社交文案”。
- 用户要求“原文和产出的所有内容都落盘到 Obsidian”。
- 用户要求“文章阅读产出”“读文产出一套 Gracker 图文材料”。
- 用户给出文章正文、URL、截图 OCR 文本或 Markdown，并要求生成可传播内容。
- 用户要求 800 字左右社交网络文案、小红书/朋友圈/即刻/公众号短帖发布稿。

不要用于：

- 只需要简单摘要，不需要图文和 Obsidian 归档。
- 只需要严格学术综述或论文阅读；优先用 paper/research 类 skill。
- 只需要直接画一张架构图；优先用 `gracker-diagrams`。
- 原文不完整且用户明确要求不要等待补全文；此时只能做“基于片段的临时分析”，必须标注边界。

## Required Skills

执行前必须加载：

1. `note-taking/obsidian`：解析 vault 路径，所有成果写入 Obsidian。
2. `gracker/gracker-diagrams`：生成 Gracker 信息图结构、图前文案和 prompt pack。
3. `gracker/gracker-resonance-writing`：生成社交网络文案并做共鸣/活人感自检。

如涉及长文技术文章，也可按需加载 `gracker/gracker-writing` 做术语、结构和长文质检参考。

## Output Directory

默认写入 Obsidian：

```text
<OBSIDIAN_VAULT>/Gracker Outputs/<YYYY-MM-DD>-<slug>/
├── index.md
├── source.md
├── analysis.md
├── structured-content.md
├── infographic-copy.md
├── prompts/
│   └── infographic.md
├── social-post.md
└── output/
    └── *.png                 # 只有实际渲染后才存在
```

目录命名规则：

- 日期使用本机当前日期，必须用工具获取，不要猜。
- `<slug>` 来自文章标题，转成短横线小写英文或拼音；无法可靠转写时用主题英文短语，例如 `ai-native-organization`。
- 如果同名目录已存在，追加 `-2`、`-3`，不要覆盖已有产物，除非用户明确要求重写。

## Workflow

### 1. Resolve Vault and Create Workspace

- 用 `note-taking/obsidian` 的规则解析 Obsidian vault 路径：优先 `OBSIDIAN_VAULT_PATH`，否则 `~/Documents/Obsidian Vault`。
- 用工具获取当前日期。
- 根据标题创建本次输出目录。
- 完成标准：目录路径确定，且不会覆盖已有成果。

### 2. Preserve Source

把原始材料完整写入 `source.md`。

`source.md` 格式：

```markdown
---
title: <文章标题>
author: <作者，未知则写 Unknown>
source_type: <user-provided-text | url | ocr | file>
created: <YYYY-MM-DD>
---

# <文章标题>

作者：<作者>
来源：<来源或“用户提供正文”>

## 原文

<完整原文，尽量保持原始段落>
```

规则：

- 不改写原文事实。
- 不补不存在的段落。
- 如果原文明显截断，在 `source.md` 顶部写明“原文不完整”，并在最终回复要求用户补全文；除非用户允许基于片段产出，否则不要进入最终文案和图文产出。

完成标准：`source.md` 已写入 Obsidian，且包含完整可追溯来源。

### 3. Read and Analyze

写 `analysis.md`，只做结构分析，不写发布稿。

必须包含：

```markdown
# 阅读分析：<标题>

## 一句话判断

## 原文主线
- 起点：
- 转折：
- 当前结论：
- 未展开但重要的问题：

## 核心观点
1. ...
2. ...
3. ...

## 论证结构
- 作者用哪些经验、观察或推理支撑判断：
- 哪些是事实：
- 哪些是解释：
- 哪些是预测或开放问题：

## 可视化结构
- 图的目标：
- 内容形状：顺序 / 中心-辐射 / 分层 / 对比 / 拆解
- 主模块 3-7 个：
- 次级标注：
- 适合强调的因果链或时间线：

## 社交传播角度
- 目标读者：
- 读者处境：
- 可共鸣问题：
- 需要保留的边界：
- 读后第一步：
```

完成标准：所有关键判断都能回到 `source.md`，事实、解释、预测没有混写。

### 4. Prepare Gracker Infographic Content

按照 `gracker-diagrams` 的强制中间文件原则，写：

1. `structured-content.md`
2. `infographic-copy.md`
3. `prompts/infographic.md`

默认使用 **Gracker 信息图**，并遵守 `gracker-diagrams` 的分页默认规则：按原文章节/小标题一章一图，不要压成一张总览。用户明确说「只要一张图」才出单页。用户说小红书、社交图、轮播、双图时，使用 **Gracker 小红书风格**；没说双图则按章节出卡。

`structured-content.md` 至少包含：

```markdown
# Gracker 图结构：<标题>

## 图类型
Gracker 信息图 / Gracker 小红书双图

## 标题

## 一句话摘要

## 主模块
1. 模块名：可见短句 + 关键解释
2. ...

## 连接关系

## 辅助标注

## 图例 / 来源 / 边界
```

`infographic-copy.md` 是最终图上可见文字准入层，必须去掉 AI 味和编辑过程感，遵守 `gracker-diagrams` 的 copy 规则。转述别人发言时，锁定前执行 `gracker-article-reading` 的 `references/social-and-copy.md`。

`prompts/infographic.md` 必须基于 `gracker-diagrams` 对应模板生成。不要把 `analysis.md` 的分析句直接搬进图上。

完成标准：三个文件都存在；图上可见文字不含泛标题、重复标题、无依据判断、编辑语和反差口号。

### 5. Write Social Post

写 `social-post.md`，默认 800 字左右中文社交网络文案。

转述别人发言时，执行 `gracker-article-reading` 的 `references/social-and-copy.md`，并加载 `gracker/gracker-writing` 的报道与问答。从原文的一问一答或带说话人的判断写起，不要把分析提纲写进发布稿。

要求：

- 不是摘要，而是可直接发布的社交网络正文。
- 开头三句内给出具体发现、问题、变化、收益或核心判断。
- 明确来源边界：这是对原文的阅读、提炼和再表达，不伪装成一手经验。
- 至少包含两类价值内容：原文证据/观点、机制解释、读者动作。
- 保留作者观点的复杂度，不把开放问题写成确定答案。
- 不编造案例、数据、读者反馈或实践经历。

#### Gracker Writing 核心约束

从 `gracker/gracker-writing` 提取这些规则，写社交文案时默认执行：

- **准确 / 有用 / 易读**：每段都推进理解；删掉不影响信息量的句子直接删。
- **先直说，再展开**：第一两句直接给判断，不用铺垫宏大背景。
- **一段一义**：每段只承担一个任务，避免在一段里同时下定义、解释机制、给动作。
- **判断带依据和边界**：判断后跟来源、条件、适用范围；不要把阶段性观察写成定律。
- **少用第一人称**：默认直接给结论或步骤，不写“我认为 / 我建议 / 我通常会”。
- **禁用结构性元叙述**：不出现“接下来我将”“下面我们来看”“首先 / 其次 / 最后”“本文将从”“这一节”等写作过程词。
- **删 AI 清嗓和强调词**：避免“其实、真正、确实、实际上、值得注意的是、这个观察很关键、这意味着、核心在于、总的来说、简而言之、归根结底、不得不说”等。
- **限制否定-纠正句式**：少用“不是 X，而是 Y / 不只是 X，还 Y / 并非 X，而是 Y / 与其说 X，不如说 Y”。能直接说 Y 就直接说。
- **避免假想读者错误**：少写“很多人以为 / 读者可能误以为”；直接描述现象和机制。
- **避免抽象名词主语 + 形容词结论**：不用“问题很复杂 / 价值很大 / 逻辑很清晰”这类评价句，改成具体对象和动作。
- **少用翻译腔物理动词**：不用“接住、击穿、打穿、打透、收口、立住、扛住、撑住、锋利”等悬空动词；改成“成立、失效、说明、呈现、验证、压住”。
- **术语和格式**：中文正文优先用直角引号；中文与英文、数字之间保留空格；已有稳定中文译法的英文词尽量换成中文，专有名词保留。


建议结构：

```markdown
# 社交网络文案：<标题>

## 发布稿

<约 800 字正文>

## 自检
- 内容是否有真实价值：
- 来源边界是否清楚：
- 是否保留原文判断边界：
- 是否至少包含两类价值内容：
- 是否没有虚构经历/数据：
- 是否没有 AI 模板痕迹：
- 读者第一步是否清楚：
```

完成标准：正文可直接发布；自检不通过时先改稿，不交付半成品。

### 6. Build Index

最后写 `index.md`，作为本次输出包入口。

格式：

```markdown
# <标题>｜Gracker 文章阅读与产出

- 日期：<YYYY-MM-DD>
- 作者：<作者>
- 来源：<来源>
- 输出类型：文章阅读 / Gracker 图文 / 社交文案

## 文件

- [[source|原文]]
- [[analysis|阅读分析]]
- [[structured-content|图结构]]
- [[infographic-copy|图前文案]]
- [[prompts/infographic|图像 Prompt]]
- [[social-post|社交网络文案]]

## 一句话结论

<来自 analysis.md 的一句话判断>

## 成图

<未渲染时写：未渲染；已渲染时写 Obsidian 图片链接，例如 `![[output/<filename>.png]]`。>

## 后续动作

- [ ] 发布前人工复核原文边界和作者观点。
```

完成标准：`index.md` 能作为 Obsidian 中的导航入口，所有链接路径有效。

### 7. Default GPT Image 2 Rendering

当原始请求包含“画图 / Gracker 风格画图 / 生成图 / 出图 / PNG / 小红书图 / 社交图”等意图时，**默认必须实际渲染图片**，不要只交付 prompt pack。用户要求“使用 Gracker 画图 skill”时就已经等价于要求出图。

- 渲染前确认 `prompts/infographic.md` 已生成。
- 默认调用 Hermes `image_generate` 工具，使用当前 Hermes 图像配置的 GPT Image 2（通常为 `image_gen.provider: fal`、`image_gen.model: fal-ai/gpt-image-2`，或用户配置的等价 GPT Image 2 后端）。
- 如果当前会话没有暴露 `image_generate`，先检查 `hermes tools list` 中 `image_gen` 是否启用；若已启用但当前会话缺少工具，说明需要新会话/网关重启后工具 schema 才会出现。此时明确报告“工具未暴露”，并要求用户重启/新会话，不要说成“没有图片生成能力”。
- 如果实际渲染，产物放入 `output/`，并在 `index.md` 添加图片链接。
- 如果图片生成凭证或后端配置失败，报告真实错误；禁止用 HTML/SVG/截图冒充最终图。

完成标准：图片文件真实存在，并经过一次视觉验收；不满足时最多重试 1 次。只有在工具未暴露或后端失败时，才允许暂交 prompt pack。

## Handling Incomplete Source

如果用户提供的原文疑似截断：

1. 先保存已有片段到 `source.md`。
2. 不继续生成最终 `social-post.md` 和 `prompts/infographic.md`，除非用户明确允许“基于片段先做”。
3. 最终回复说明：已保存片段、缺少哪里、需要用户补充完整原文。

不要为了完成流程而编造文章后半部分。

## Final Response Format

最终只输出简短交付摘要：

```text
已完成 Gracker 文章阅读与产出。

- 标题：...
- Obsidian 入口：...
- 原文：...
- 阅读分析：...
- 图结构：...
- 图前文案：...
- 图像 Prompt：...
- 社交文案：...
- 成图：未渲染 / ...
- 备注：...
```

如果原文不完整：

```text
已先把现有片段落盘，但原文被截断，暂不生成最终图文和社交发布稿。

- Obsidian 入口：...
- 已保存片段：...
- 缺口：原文在“...”后截断

请补充完整原文后，我再继续跑完整产出流程。
```

## Common Pitfalls

1. **把摘要当社交文案。** 社交文案要有读者处境、机制、边界和第一步，不是复述原文目录。
2. **只交 prompt，不落盘。** 用户要求所有内容进 Obsidian 时，Obsidian 是正式产物位置。
3. **跳过中间文件。** Gracker 图必须先有结构、copy 和 prompt；不能直接把原文塞给图像模型。
4. **原文截断还硬写。** 缺原文就标注缺口，请用户补全文；不要补不存在的结论。
5. **事实、解释、预测混写。** 分析和发布稿都要区分来源性质。
6. **用 AI 味结构词。** 发布稿里不要出现“首先/其次/最后”“本文将从”“值得注意的是”等模板导航。
7. **覆盖旧产物。** 同名输出目录已存在时追加编号，除非用户明确要求覆盖。

## Verification Checklist

- [ ] 已加载 Obsidian、Gracker diagrams、Gracker resonance writing 相关 skill。
- [ ] 已解析真实 Obsidian vault 路径。
- [ ] `source.md` 保存了完整原文或明确标注截断。
- [ ] `analysis.md` 区分事实、解释、预测和边界。
- [ ] `structured-content.md`、`infographic-copy.md`、`prompts/infographic.md` 已生成或因原文不完整明确暂停。
- [ ] `social-post.md` 约 800 字，可直接发布，并通过自检。
- [ ] `index.md` 链接所有产物。
- [ ] 最终回复包含所有路径，不刷屏粘贴全文。
