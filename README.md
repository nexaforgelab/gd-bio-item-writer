# 广东初中生物命题助手 / Guangdong Junior Biology Item Writer

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## 中文介绍

广东初中生物命题助手是一个面向广东省初中生物教师、教研员和命题组的 Codex Skill。它用于辅助设计“基于国内外最新科研/新闻的情境综合题”，强调先检索真实来源，再把科研或新闻事实降维为初中可理解、可作答、可评分的情境材料，最后输出试题、答案、评分标准、命题说明、审校报告和出处清单。

本项目适配《义务教育生物学课程标准（2022年版）》和广东初中常见国家审定教材内容。由于广东各地学校可能使用人教版、北师大版等不同教材，正式用于考试前请按本校教材版本和教学进度复核。

### 核心能力

- 大规模检索最新真实新闻、论文、政府和科研院所资料。
- 优先选取广东、华南、粤港澳大湾区和学生生活相关情境。
- 将前沿科研材料降维为初中可读、可答、可评分的题目。
- 生成 1 道情境综合题或完整练习卷，并配套答案、评分标准和双向细目表。
- 对科学性、不超纲、表述规范、价值导向、公平性和版权引用进行审校。
- 在末尾附完整出处清单，区分“本题直接使用”和“延伸参考”。

### 适用对象

- 广东省七至九年级生物学教师
- 初中生物备课组、教研员、命题组
- 需要制作单元测、期中期末卷、中考复习题、课堂情境题的教师
- 需要把新闻、论文、科研院所成果转化为初中生物题目的教育内容维护者

### 如何触发

教师可以用自然语言触发，例如：

- 帮我出一道广东初中生物红树林生态情境综合题。
- 结合最近科研新闻，设计一道八年级遗传与变异综合题。
- 我要一题登革热防控材料题，适合广东初中期末复习。
- 用最新论文素材编一道光合作用与生态系统综合题。
- 帮我审校这道生物情境题是否超纲，并补评分标准。
- 给我生成双向细目表、答案、评分标准和出处清单。

### 推荐输入格式

```text
年级：八年级
教材版本：人教版
主题：传染病与免疫
情境偏好：广东登革热防控最新新闻
题型：情境综合题
小问数：4问
总分：12分
难度：中等
使用场景：期末复习
核心素养：科学思维、态度责任
```

如果教师只给出一句话，Skill 会先清单式追问缺失信息；若教师要求“你自行决定”，则按广东本土情境、1 道综合题、3—4 小问、中等难度生成。

### 输出内容

完整输出固定包括：

1. 命题信息
2. 情境材料
3. 试题
4. 参考答案与评分标准
5. 命题说明
6. 审校报告
7. 【附录·素材出处清单】

### 目录结构

```text
gd-bio-item-writer/
├── SKILL.md
├── README.md
├── LICENSE
├── templates/
│   ├── 双向细目表.md
│   ├── 试题模板.md
│   ├── 评分标准模板.md
│   ├── 审校报告模板.md
│   └── 出处清单模板.md
├── rules/
│   ├── 课标与学段约束.md
│   ├── 命题要点-按主题.md
│   ├── 广东本土素材库.md
│   ├── 检索源清单.md
│   ├── 科学性常见错误清单.md
│   └── 合规与价值观红线.md
├── examples/
│   └── 样题示例.md
├── tests/
│   └── 测试报告.md
└── outputs/
    └── 初三生物期中考试题.md
```

### 维护指南

#### 更新课标与教材约束

维护 [rules/课标与学段约束.md](rules/课标与学段约束.md)：

- 若广东地区教材版本或教学进度有新变化，补充“版本确认”说明。
- 若中考命题范围或区域教研要求调整，更新“超纲判定标准”。
- 若学校使用校本进度，建议在命题前额外确认“学生已学内容”。

#### 更新主题命题规则

维护 [rules/命题要点-按主题.md](rules/命题要点-按主题.md)：

- 补充每个学习主题的新情境角度。
- 将命题中反复出现的易错设问加入“易超纲提醒”。
- 对新技术材料标注初中可考边界，例如基因编辑只考遗传物质、变异、伦理态度，不考分子机制。

#### 更新广东素材库

维护 [rules/广东本土素材库.md](rules/广东本土素材库.md)：

- 每学期补充广东省林业局、卫健委、农业农村厅、生态环境厅、高校院所发布的新素材。
- 对素材标注可对应的知识点，如生态系统、传染病、绿色植物、遗传变异、生物多样性。
- 删除过时或无法核验的新闻链接。

#### 更新检索源

维护 [rules/检索源清单.md](rules/检索源清单.md)：

- 优先保留权威、稳定、可访问来源。
- 对预印本、媒体二次转述、企业宣传稿添加风险提示。
- 每年至少检查一次常用数据库、政府网站和科研院所官网链接是否可用。

### 使用注意

- 不要直接把论文摘要搬进题干，必须改写为初中阅读量。
- 不要把“最新科研结论”设计成死记硬背题，要让学生用课内知识解释材料。
- 不要让学生回答未学过的专有名词机制。
- 不要使用没有出处的数据。
- 不要将涉及疾病、遗传病、地区差异的内容写成歧视性或污名化表达。
- 不要把单一研究结论夸大成确定规律。

## English Introduction

Guangdong Junior Biology Item Writer is a Codex Skill for junior secondary biology teachers, teaching researchers, and assessment designers in Guangdong, China. It helps create context-rich biology assessment items based on recent scientific research, public health updates, environmental news, and authoritative reports.

The Skill is designed around the 2022 Compulsory Education Biology Curriculum Standards in China and common nationally approved junior biology textbooks used in Guangdong. Because textbook editions and teaching progress vary by school, teachers should review all generated items before using them in formal assessments.

### What It Does

- Searches for recent, verifiable sources such as papers, official reports, authoritative media, and research institute updates.
- Prioritizes Guangdong, South China, Greater Bay Area, and student-life-related contexts.
- Adapts advanced scientific or news materials into junior-level biology contexts.
- Produces contextual integrated questions, answer keys, scoring rubrics, specification tables, and review reports.
- Checks scientific accuracy, curriculum boundaries, wording, values, fairness, and citation compliance.
- Appends a source list that separates directly used sources from extended references.

### Typical Users

- Grade 7—9 biology teachers in Guangdong
- Biology lesson preparation groups and teaching researchers
- Assessment teams designing unit tests, midterms, finals, and review items
- Educational content maintainers who adapt research and news into classroom assessment tasks

### Example Prompts

```text
Create a Guangdong junior biology integrated question about mangrove ecosystem protection.
Design a Grade 8 genetics and variation item using recent scientific news.
Write a dengue prevention context question for junior biology review in Guangdong.
Generate an item specification table, answer key, scoring rubric, and source list.
Review this biology context item for scientific accuracy and curriculum overreach.
```

### Suggested Input Format

```text
Grade: Grade 8
Textbook edition: People's Education Press
Topic: Infectious diseases and immunity
Preferred context: Recent Guangdong dengue prevention news
Item type: Contextual integrated question
Sub-questions: 4
Total score: 12
Difficulty: Medium
Use case: Final review
Core competencies: Scientific thinking, responsibility
```

### Output Format

The full output follows a fixed structure:

1. Item information
2. Context material
3. Question
4. Reference answer and scoring rubric
5. Design rationale
6. Review report
7. Appendix: source list

### License

Copyright 2026 nexaforgelab.

This project is licensed under the [Apache License 2.0](LICENSE).
