# Academic Paper Writing Skill

## 概述
专业学术论文写作指南，专为生物信息学/医学研究设计。覆盖从初稿到修回的完整写作流程。**默认按 Nature 主刊标准写作**，除非指定其他期刊。

---

## 一、写作原则

### 核心原则
1. **先写完再改**：初稿追求完整性而非完美，逐段迭代优化
2. **一句话一个信息**：避免长句堆砌，英文句子不超过 25 词
3. **主动语态优先**：Methods 用被动（客观），其余部分可用主动增强可读性
4. **数据驱动叙事**：每句结论必须有数据支撑，避免空泛陈述
5. **跨学科可读性**（Nature 核心要求）：面向非本领域读者，避免黑话，首次出现的缩写在文中定义

### Nature 特色写作原则
- **Summary Paragraph 而非传统 Abstract**：约 200 字，面向跨学科读者
- **标题极短**：≤75 字符（含空格），不超过 2 行印刷
- **正文极简**：2500-4300 词，技术细节移入 Methods 或 Supplementary
- **"Here we show" 句式**：在 Summary Paragraph 中用于引出核心结论

### 写作风格矩阵

| 章节 | 时态 | 语态 | Nature 特殊要求 |
|------|------|------|-----------------|
| Summary Paragraph | 现在时（背景）/现在完成时（缺口）| 主动为主 | ≈200 词，含 "Here we show..." 句 |
| Main Text (Results+Discussion) | 过去时（结果）/现在时（解释）| 主动为主 | 极简，2500-4300 词 |
| Methods | 过去时 | 被动为主 | ≤3000 词，含统计子节 |
| Figure Legends | 现在时 | 主动 | <250 词/图，标题句开头 |

---

## 二、Nature 稿件结构（完整顺序）

```
1. Title                    — ≤75 字符，无数字/缩写/标点
2. Authors                  — 通讯作者标 *，共同一作不超3人标符号
3. Affiliations             — 含现地址（dagger 标）
4. Summary Paragraph        — ≈200 词，面向跨学科读者
5. Main Text                — 子标题 ≤40 字符
6. Main References          — ≤50 篇
7. Tables                   — 每表配简短标题句
8. Figure Legends           — <250 词/图
9. Methods                  — ≤3000 词（仅在线发表）
   ├─ Data Availability     — 独立声明
   ├─ Code Availability     — 独立声明
   └─ Statistics            — 统计方法详述
10. Methods References      — 不计入 50 篇上限
11. Acknowledgements        — 简洁，不感谢匿名审稿人
12. Funding Statement       — 注明资助来源
13. Author Contributions    — 每作者具体贡献
14. Competing Interests     — 必须声明
15. Additional Information  — 通讯作者行 + Supplementary 行
16. Extended Data Legends   — Extended Data 图/表图注
```

---

## 三、Nature Summary Paragraph 模板

Nature 不使用传统 Abstract，而是 Summary Paragraph（约 200 词，带引用）。

```
第 1 层（2-3 句）：基础层面的领域介绍
→ 面向非本领域读者，用通俗语言解释研究背景

第 2 层（1-2 句）：研究背景与理由
→ 说明为什么要做这个研究

第 3 层（核心句）：以 "Here we show..." 引出主要结论
→ 这是 Nature 标志性句式

第 4 层（2-3 句）：将发现放入更广泛的科学视野
→ 说明该研究如何推动了领域发展
```

**Nature 官方示例参考**：https://www.nature.com/documents/nature-summary-paragraph.pdf

**注意事项**：
- 避免数字、缩写、首字母缩略词，除非必要
- 不重复 main text 的具体数据
- 每句话要有意义，而非空洞陈述

---

## 四、Nature 标题规范

### 硬性要求
- ≤75 字符（含空格）
- 不超过两行印刷
- 通常不含数字、缩写、标点符号
- 避免技术术语和主动动词

### 标题优化示例

| ❌ 过长/不符 | ✅ Nature 风格 |
|------------|---------------|
| Upregulation of HSPA12A is Significantly Associated with Poor Prognosis in Esophageal Squamous Cell Carcinoma Patients | HSPA12A promotes oesophageal cancer progression |
| Comprehensive Multi-Omics Analysis of Disulfidptosis-Related Genes Reveals a Novel Prognostic Signature in Pancreatic Adenocarcinoma | A disulfidptosis-based prognostic signature for pancreatic cancer |
| Immune Infiltration Landscape Differences Between ENE-Positive and ENE-Negative Metastatic Lymph Nodes in Oral Squamous Cell Carcinoma | Immune landscapes of metastatic lymph nodes in oral cancer |

### 打磨策略
1. 先写一个描述性标题
2. 删掉所有修饰词（"significantly", "comprehensive", "novel"）
3. 将核心发现压缩为 <75 字符
4. 检查是否通俗到任何科学家都能理解

---

## 五、Nature Main Text 写作

### 长度控制（极重要）
- **6 页 Article**：≈2,500 词 + 4 个 modest 图表
- **8 页 Article**：≈4,300 词 + 5-6 个 modest 图表
- 1 个 modest 图表 ≈ 1/4 页 ≈ 270 词
- **复合大图占半页 ≈ 600 词，正文需相应缩减**

### 子标题规范
- ≤40 字符（含空格）
- 用于导航，帮助读者定位
- 示例：`HSPA12A expression in ESCC` (29 字符)

### 正文写作策略
由于 Nature 正文极短，必须：
1. **把技术细节塞进 Methods**：数据库版本、软件参数、统计方法 → 全放 Methods
2. **只保留最核心的科学叙事**：删掉所有"过渡段"和重复描述
3. **图和 Figure Legend 承担叙述功能**：Legend 写 <250 词，足够传达关键信息
4. **讨论和结果融合**：Nature 的 Main Text 不严格区分 Results/Discussion，而是连续叙述

---

## 六、Nature Methods 写作

### 结构要求
- 位于 Figure Legends 之后
- **仅在线发表**，不出现在印刷版
- ≤3,000 词（典型长度）
- 用短粗体小标题分隔不同方法

### 必须包含的子节
```
Reagents
Cell lines / Animal models（如适用）
[具体实验方法 1]
[具体实验方法 2]
...
Statistics
Data availability
Code availability
```

### Statistics 子节要求
Nature 对统计报告要求极严：
- 所有统计检验的类型（单尾/双尾）
- 精确 n 值（报告具体数值而非范围）
- 误差线定义（SD/SEM/CI）
- 精确 P 值（显著和不显著都要）
- ANOVA：报告 F 值和自由度
- t 检验：报告 t 值和自由度
- 重复实验次数（代表性结果）

### Data & Code Availability
- 必须提供公开数据库的 accession number(s)
- 审稿期间必须提供完整数据访问
- 参考：https://www.nature.com/authors/policies/availability.html

---

## 七、Nature 图表规范

### 尺寸
| 类型 | 宽度 | 最大高度 |
|------|------|----------|
| 单栏 | 90 mm | 170 mm |
| 双栏 | 180 mm | 170 mm |
| 1.5 栏 | 120-136 mm | 170 mm |

### 技术参数
| 参数 | 要求 |
|------|------|
| 分辨率 | ≥300 dpi |
| 色彩模式 | RGB |
| 字体 | Arial 或 Helvetica，统一 |
| 字号 | 5-7pt（终稿尺寸下）|
| 色彩 | 避免红绿对比，避免 rainbow 色阶 |
| 终稿格式 | 矢量优先（.ai/.eps/.pdf/.svg），可编辑图层 |

### Figure Legend
- <250 词
- **以简短标题句开头**（描述图中展示了什么）
- 接着是各 panel 的描述
- **不描述实验结果或方法**——只描述图中画了什么
- 足够详细，使图和图注可以脱离正文被理解

---

## 八、Nature Cover Letter

```
Dear Editor,

We submit our manuscript entitled "[Title ≤75 字符]"
for consideration for publication in Nature.

[2-3 句：简要说明研究做了什么、核心发现、为什么重要。
重点是 broader significance 而非技术细节.]

We believe this work will be of broad interest to
the readership of Nature because [跨学科意义].

This manuscript has not been published and is not
under consideration elsewhere. All authors have
approved the submission and the authors declare no
competing interests.

Sincerely,
[Corresponding Author]
```

**Nature Cover Letter 特别注意**：
- 不要重复 Summary Paragraph 或正文内容
- 重点回答"为什么适合 Nature"而非"做了什么"
- 可声明利益冲突、相关在投工作
- Cover letter 不传给审稿人

---

## 九、审稿回复策略

### 回复结构
```
Reviewer Comment #X: [原文引用]

Response: [简洁回应]

Action: [具体修改 + 在稿件中的位置]
```

### 策略原则
1. **先感谢，再回应**
2. **逐条回复，不合并**
3. **区分 Nature 的 editorial reject vs review reject**：前者是编辑关（新意/广度不足），后者是审稿关
4. **被拒稿时**：Nature 拒稿率 >90%，区分 "reject without review" 和 "reject after review"
5. **语气谦逊**：避免 defensive，用 "we appreciate this suggestion"/"we have now..."

---

## 十、初稿写作顺序（Nature 优化版）

```
1. Figures + Figure Legends  — 先做图，Nature 图是故事核心
2. Methods                   — 机械化，把技术细节全丢进去
3. Main Text                 — 围绕 Figure 写极简叙事
4. Summary Paragraph         — 最后提炼，面向跨学科读者
5. Title                     — 压缩到 ≤75 字符
6. Cover Letter              — 说明 Nature 适合度
```

---

## 十一、Nature vs 子刊 vs 普通 SCI 关键差异

| 特征 | Nature 主刊 | Nature 子刊 | 普通 SCI |
|------|-----------|------------|----------|
| Abstract 格式 | Summary Paragraph（~200 词，引文式） | 传统 abstract | 传统 abstract |
| 标题长度 | ≤75 字符 | 较灵活 | 较灵活 |
| 正文长度 | 2500-4300 词 | 3000-5000 词 | 通常宽松 |
| 参考文献 | ≤50 | 50-70 | 通常无硬上限 |
| Methods 位置 | 独立段，仅在线 | 正文内或独立 | 正文内 |
| 受众 | 全科学界 | 领域内 | 领域内 |
| 拒稿率 | >90% | 60-80% | 因期刊而异 |
| 初稿格式 | 灵活（PDF/Word 单文件） | 灵活 | 按期刊 |

---

## 十二、常见错误与改进

| ❌ 避免 | ✅ 改用 |
|--------|--------|
| `It is well known that...` | 直接引用文献 |
| `There are many studies about...` | 具体引用 + 说明关系 |
| `played an important role` | `contributed to / regulated / mediated` |
| `significantly different` | 给出 p 值和效应量 |
| `somewhat / quite / very` | 删除或用具体数据替代 |
| `a total of n samples` | `n samples` |
| `in order to` | `to` |
| `It has been reported that` | 直接引用 `[Author] et al. showed that` |
| 中文逗号/引号 | 英文标点 |
| `et al` | `et al.` |
| 标题 >75 字符 | 压缩到 ≤75 字符 |
| Summary Paragraph 含具体数字 | 面向跨学科读者，避免数字 |
| 正文超过 5000 词 | Nature 要求 2500-4300 |

---

## 十三、中译英要点

1. **先理解后翻译**：理解整句含义 → 英文思维重构 → 不是逐字翻译
2. **中英差异**：
   - 中文重意合（parataxis），英文重形合（hypotaxis）
   - 中文多用逗号连接，英文需要显式逻辑连接词
   - 英文段落开始于主题句（topic sentence）
3. **生信高频词汇对照**：
   - 预后 = prognosis/prognostic
   - 差异表达 = differentially expressed
   - 富集分析 = enrichment analysis
   - 免疫浸润 = immune infiltration
   - 肿瘤微环境 = tumor microenvironment (TME)
   - 生存分析 = survival analysis
   - 多因素分析 = multivariate analysis
