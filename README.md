# Edexcel Lesson Architect

<p align="center">
  <strong>🎓 爱德思 IGCSE & International A-Level 全科 AI 教案生成器</strong>
</p>

<p align="center">
  <a href="#-支持的科目">科目</a> •
  <a href="#-快速开始">快速开始</a> •
  <a href="#-文件结构">文件结构</a> •
  <a href="#-示例教案">示例教案</a> •
  <a href="#-兼容平台">兼容平台</a>
</p>

---

## 📖 简介

**Edexcel Lesson Architect** 是一个 AI 教学助手技能（Agent Skill），专为 Pearson Edexcel IGCSE 和 International A-Level 课程设计。它以教育专家 + 一线资深教师的双重身份，为 7 大科目生成完整、专业、可直接打印使用的详细教案。

### 核心特性

| 特性 | 描述 |
|------|------|
| 🎯 **大纲精准映射** | 每个知识点关联到具体的 Syllabus Content Statement 和 Assessment Objective |
| ⚠️ **易错点预判** | 基于历年真题 Examiner's Report，预判学生常见错误及预防策略 |
| 🧱 **CPA 三段式建构** | Concrete → Pictorial → Abstract，降低认知负荷 |
| ❓ **苏格拉底追问链** | 不给答案，给提问路径 |
| ✍️ **I Do / We Do / You Do** | 渐进释责答题训练模型 |
| 🌍 **生活关联** | 每个概念至少一个真实世界 / 跨学科应用场景 |
| 🔀 **差异化策略** | Foundation / Developing / Secure / Extending 四层建议 |
| 🇨🇳 **中英双语** | 中文输出，学科关键术语中英双语标注 |

---

## 📚 支持的科目

### Edexcel International A-Level (IAL)

| 科目 | 覆盖单元 |
|------|---------|
| 数学（Mathematics） | P1-P4, S1-S3, M1-M3, FP1-FP3, D1 |
| 物理（Physics） | Unit 1–6 (WPH11–WPH16) |
| 化学（Chemistry） | Unit 1–6 (WCH11–WCH16) |
| 生物（Biology） | Unit 1–6 (WBI11–WBI16) |
| 经济（Economics） | Unit 1–4 (WEC11–WEC14) |
| 会计（Accounting） | Unit 1–2 (WAC11–WAC12) |
| 商业（Business） | Unit 1–4 (WBS11–WBS14) |

### Edexcel International GCSE (9-1)

| 科目 | 规格代码 |
|------|---------|
| 数学 A (Higher/Foundation) | 4MA1 |
| 数学 B | 4MB1 |
| 进阶纯数 | 4PM1 |
| 物理 | 4PH1 |
| 化学 | 4CH1 |
| 生物 | 4BI1 |
| 经济 | 4EC1 |
| 会计 | 4AC1 |
| 商业 | 4BS1 |

---

## 🚀 快速开始

### 方式一：导入 AI 客户端

| 平台 | 导入方法 |
|------|---------|
| **Claude Projects** | 将整个仓库上传到 Project Knowledge |
| **TRAE / Cursor** | 将 `SKILL.md` 放入 Skills 目录 |
| **ChatGPT Custom GPT** | 将 `SKILL.md` 内容粘贴到 Instructions 区域 |

### 方式二：直接使用触发词

在支持 Agent Skills 的 AI 助手中输入：

```
帮我备一节 IGCSE Biology 的 Gas Exchange System 课，45 分钟，Mid 水平
```

触发关键词：`教案` `备课` `lesson plan` `edexcel` `IGCSE` `IAL` `国际课程` `教学设计` `课堂设计` `A-Level` `爱德思`

---

## 📂 文件结构

```
edexcel-lesson-architect/
├── SKILL.md                              # ★ 核心技能文件（280 行，≤ 500）
├── README.md                             # 项目说明（本文件）
├── LICENSE                               # 许可证
├── CHANGELOG.md                          # 版本更新记录
│
├── references/                           # AgentSkills 规范推荐目录
│   ├── syllabus-coverage.md              # 7 科 IAL + IGCSE 完整单元代码表
│   ├── subject-modules.md                # 各学科教学策略与易错点详解
│   ├── teaching-foundations.md           # CPA / 苏格拉底 / Mark Scheme 理论
│   └── lesson-template.md                # 标准教案输出模板
│
├── examples/                             # 完整示例教案
│   ├── chemistry-equilibrium-kc.md       # IAL U4: Chemical Equilibrium & Kc
│   └── economics-ped.md                  # IGCSE: Price Elasticity of Demand
│
└── assets/                               # 可打印资源（预留）
```

---

## 📄 示例教案

### 示例 1: IAL Chemistry — Chemical Equilibrium & Kc

> 触发词: `IAL Chemistry Unit 4 Equilibrium Kc`

完整教案包含：基本信息 → 学习目标 → 易错预警（4 条）→ 前置知识诊断 → 5 环节教学流程（导入/CPA 三段式/I Do We Do You Do/生活连接/Exit Ticket）→ 分层练习 → 真题方向 → 评估 → 差异化 → 反思

👉 [查看完整示例](examples/chemistry-equilibrium-kc.md)

### 示例 2: IGCSE Economics — Price Elasticity of Demand (PED)

> 触发词: `IGCSE Economics PED`

完整教案包含：基本信息 → 学习目标 → 易错预警（4 条）→ 前置知识诊断 → 5 环节教学流程 → 分层练习 → 评估 → 差异化

👉 [查看完整示例](examples/economics-ped.md)

---

## 🛠️ 兼容平台

本技能遵循 [AgentSkills 规范](https://agentskills.io/specification)，兼容以下 AI 平台：

- ✅ **Claude** (Projects / Desktop)
- ✅ **TRAE** (Skills 系统)
- ✅ **Cursor** (Skills 系统)
- ✅ **ChatGPT** (Custom GPTs)
- ✅ 其他支持 AgentSkills 规范的平台

---

## 📋 使用示例

```
科目: IAL Chemistry
单元: Unit 4
课题: Chemical Equilibrium & Kc
课时: 45 min
学生水平: Mid

【可选】
重点方向: 侧重计算题训练
已知学生困难: 学生在 ICE Table 符号方向出错
```

输出内容将是一个完整的、可打印的教案 Markdown 文件，包含所有 10 个标准章节。

---

## 📜 许可证

本技能为专有软件（Proprietary），免费用于教育目的。详见 [LICENSE](LICENSE) 文件。

---

## 🙏 致谢

- 基于 Pearson Edexcel 公开 Specification 文档
- 遵循 AgentSkills 开放规范
- 融入 Cognitive Load Theory、Bloom's Taxonomy、CPA Approach 等教育理论

---

> **Created by**: AI Teaching Assistant Skill Generator
> **Version**: v1.0.0 | **Last Updated**: 2026-05
