<!-- trigger: IAL Chemistry Unit 4 Chemical Equilibrium Kc -->
# 📋 教案：Chemical Equilibrium & Equilibrium Constant Kc

---

## 📌 基本信息

| 项目 | 内容 |
|------|------|
| **科目** | Chemistry（化学） |
| **课程类型** | IAL |
| **单元** | Unit 4: Rates, Equilibria and Further Organic Chemistry |
| **课题** | Chemical Equilibrium & Equilibrium Constant Kc |
| **课时** | 45 min |
| **学生水平** | Mid |
| **大纲编号** | Topic 11: Equilibrium II — 11.1-11.4 |
| **关联 AO** | AO1 35%; AO2 40%; AO3 25% |

---

## 🎯 学习目标

| 层级 | 学习目标 | 对应 AO |
|------|---------|---------|
| **Know** | 陈述动态平衡（dynamic equilibrium）的定义，写出 Kc 表达式 | AO1 |
| **Understand** | 解释 Kc 值大小与平衡位置的关系；区分 Kc 值的改变 vs 平衡位置的移动 | AO1/AO2 |
| **Apply** | 利用 ICE Table 计算 Kc 值和平衡浓度 | AO2 |
| **Analyse** | 分析温度、浓度、压强变化对 Kc 值和平衡位置的不同影响 | AO3 |

---

## ⚠️ 易错预警

| # | 常见错误 | 错误原因分析 | 预防与纠错策略 | 真题指向 |
|---|---------|------------|-------------|---------|
| 1 | 混淆"Kc 值改变"与"平衡位置移动"——认为加反应物会改变 Kc | 学生把因果关系搞反了。Kc 是温度的函数，不受浓度/压强影响 | 用「温度是唯一的 Kc 改变因素」反复强调；设计对比表格 | 类似 Jun 2022 Q18 |
| 2 | Kc 表达式写成包括固体/纯液体 | 不理解 homogeneous vs heterogeneous equilibrium | 强调 [solid] 和 [liquid] 浓度恒定 = 1，不写入 Kc | Jan 2023 Q16(b) |
| 3 | Kc 单位计算错误——忘记 (mol dm⁻³)^n 的指数来自 stoichiometry | 学生不检查 Kc 表达式分子的总指数 vs 分母的总指数 | 强制学生每次写完 Kc 表达式后写出单位推导 | 几乎每次考试都有 |
| 4 | ICE Table 中 change 行的符号方向搞反 | 没有明确判断反应方向（Qc vs Kc） | "四步法"：① 算 Qc ② 判断方向 ③ 写 ICE ④ 解方程 | Jun 2023 Q17 |

---

## 📝 前置知识检查

**必备前置知识：**
1. Le Chatelier's Principle（勒夏特列原理）—— Unit 2 内容
2. 浓度的表示方法和单位（mol dm⁻³）
3. 基础代数——解一元二次方程
4. 化学方程式的 mole ratio

**快速诊断问题：**
> 对于反应 2SO₂ + O₂ ⇌ 2SO₃，如果增加 O₂ 的浓度，平衡会往哪个方向移动？为什么？（请用 Le Chatelier's Principle 解释，30 秒思考）

---

## 🏗️ 教学流程

### 环节 1: 导入 / Starter（⏱ 5 min）

#### 策略 A: "一张图引发的思考"

**教师活动**：展示两杯水——一杯敞口（水不断蒸发），一杯加盖（水蒸气与水达成平衡）。

**核心问题**：
> "两杯水看起来一样安静，但它们的分子层面发生了什么不同的事？"

**预期学生反应**：
- 敞口杯：水分子离开→不回来（open system，无平衡）
- 加盖杯：离开 = 回来（closed system，动态平衡）

**过渡语**：
> "所以平衡不是'什么也不发生'，而是'正反两个方向以相同速率在发生'。今天我们要把这个直觉变成可以量化的数字——Kc。"

---

### 环节 2: 概念建构（⏱ 20 min）

#### 2a. 第一次讲解：具体 → 半抽象（⏱ 8 min）

**教学方法**: 类比——"舞池模型"

**教师讲解语言**：
> "想象一个舞池。舞池里有人在跳舞（reactants → products），也有人在休息（products → reactants）。当进入舞池跳舞的人数和回到座位休息的人数相等时，舞池中跳舞和休息的比例就不再变化了——这就是**动态平衡**（dynamic equilibrium）。
>
> 现在，如果音乐变得更嗨（= 升高温度），更多人从座位涌向舞池——平衡往产物方向移动。但舞池的'容量比例'Kc 也因温度永久改变了。"

**板书/PPT 要点**：
- 动态平衡：Rate(forward) = Rate(backward) ≠ 0
- Kc = [Products]^系数 / [Reactants]^系数
- Kc 只随温度改变！

**检查理解**：
> "Kc 大（>1）说明平衡偏哪边？Kc 小（<1）呢？"

---

#### 2b. 第二次讲解：半抽象 → 抽象（⏱ 8 min）

**教学方法**: ICE Table 实操

**引导提问链**：
> **Q1**: "我往 1 dm³ 容器里放了 2 mol 的 H₂ 和 1 mol 的 I₂，它们反应生成 HI。平衡时我测到还有 0.4 mol H₂。I₂ 还剩多少？"
> *预期回答*: 需要用方程的 mole ratio —— 消耗了 1.6 mol H₂，所以消耗 1.6 mol I₂...等等，初始只有 1 mol I₂！所以 H₂ 是 excess？
> *教师纠正*: 反应是 H₂ + I₂ ⇌ 2HI，ratio 是 1:1:2。消耗了 2 - 0.4 = 1.6 mol H₂，但初始只有 1 mol I₂——所以 I₂ 是 limiting reagent！实际消耗的 I₂ = 1 mol，H₂ 也只消耗 1 mol（不是 1.6！）——等等这不对。让我重新出数据。

> *重新设计*: 初始 2 mol H₂ + 2 mol I₂，平衡时 [HI] = 3 mol。H₂ 还剩多少？

> **Q2**: "ICE 表中的 C 行——你怎么知道应该写 +x 还是 -x？"
> *预期回答*: 需要看反应往哪边移动。

> **Q3**: "为什么 Kc 的单位有时候有，有时候没有？"
> *预期回答*: 取决于分子和分母的总 mole 数是否相等。

**⚠️ 此处学生通常会卡在**：ICE Table 中 change 行的正负号判断。突破方法：让学生先算 Qc（如果给了初始浓度），或直接根据反应方向判断。

---

#### 2c. 变式与反例（⏱ 4 min）

| 类型 | 内容 | 关键特征 |
|------|------|---------|
| **正例 1** | H₂ + I₂ ⇌ 2HI | 分子分母 mole 数相等 → Kc 无单位 |
| **正例 2** | N₂ + 3H₂ ⇌ 2NH₃ | 分子 2、分母 4 → Kc 有单位 mol⁻² dm⁶ |
| **反例** | CaCO₃(s) ⇌ CaO(s) + CO₂(g) | Kc = [CO₂] — 固体不写入！学生常写成 Kc = [CaO][CO₂]/[CaCO₃] |

**教学提示**：
> 反例非常重要！很多学生会自动把所有物质写入 Kc 表达式。请明确强调：只有 gases 和 aqueous solutions 才写入。

---

### 环节 3: 答题应用（⏱ 10 min）

**典型题型分析**：

| 题型 | 命令词 | 分值 | 考察重点 |
|------|--------|------|---------|
| Kc 表达式书写 | Write/State | 1-2 | 正确的公式形式 |
| Kc 值计算 | Calculate | 3-5 | ICE Table + 代数 |
| 条件影响分析 | Explain/Predict | 3-4 | Kc vs 位置的区别 |

---

**I Do（教师示范）**：

> **题目**: "At 700 K, 0.50 mol of N₂ and 0.80 mol of H₂ are placed in a 1.0 dm³ container. At equilibrium, 0.20 mol of NH₃ is present. Calculate Kc for N₂ + 3H₂ ⇌ 2NH₃."
>
> **解题过程拆解**:
> 1. 标注已知：Initial: [N₂]=0.50, [H₂]=0.80, [NH₃]=0; Eq: [NH₃]=0.20
> 2. ICE Table：
>    | | N₂ | H₂ | NH₃ |
>    |---|---|---|---|
>    | I | 0.50 | 0.80 | 0 |
>    | C | -0.10 | -0.30 | +0.20 |
>    | E | 0.40 | 0.50 | 0.20 |
> 3. Kc = [NH₃]² / ([N₂][H₂]³) = (0.20)² / (0.40 × 0.50³) = 0.04 / 0.05 = 0.80
> 4. 单位: mol⁻² dm⁶
> 5. Final answer: Kc = 0.80 mol⁻² dm⁶
>
> **Mark Scheme 得分点**：
> - M1: 正确 set up ICE table
> - M2: 正确代入 Kc 表达式
> - A1: Kc = 0.80
> - B1: 正确的单位

---

**We Do（师生共做）**：

> **题目**: "For PCl₅ ⇌ PCl₃ + Cl₂, initially 0.80 mol PCl₅ in 2.0 dm³. At equilibrium, 30% has dissociated. Calculate Kc."

---

**You Do（独立练习）**：

> **题目**: "2SO₂ + O₂ ⇌ 2SO₃ at 800 K. A 2.0 dm³ flask contains 0.60 mol SO₂, 0.40 mol O₂, and 0.20 mol SO₃ at equilibrium. Calculate Kc with units."
>
> **评分要点**：
> - [SO₂] = 0.30, [O₂] = 0.20, [SO₃] = 0.10
> - Kc = (0.10)² / (0.30² × 0.20) = 0.01/0.018 = 0.556
> - 单位: mol⁻¹ dm³
> - Final: 0.556 mol⁻¹ dm³ (or 0.56)

---

### 环节 4: 生活连接（⏱ 5 min）

#### 连接 1: 哈勃制氨法（Haber Process）——化学平衡的工业应用

| 维度 | 内容 |
|------|------|
| **学科内关联** | Le Chatelier's Principle + Kinetics（速率）vs Equilibrium（产率）的权衡 |
| **跨学科连接** | 经济学——成本-收益分析；环境科学——氮肥的环境影响 |
| **现实世界应用** | Haber Process 年产约 1.8 亿吨氨，养活了地球约一半的人口（氮肥） |
| **讨论问题** | > "Haber Process 用 450°C 和 200 atm。但低温利于产率（exothermic），高压利于产率（fewer gas moles）。为什么不降到 200°C 或升到 1000 atm？" |

---

### 环节 5: 总结（⏱ 5 min）

**🔑 本课 3 个关键要点**：
1. Kc 是温度的函数——**只有温度改变 Kc 值**
2. ICE Table 是计算 Kc 的唯一可靠方法——**别跳步骤**
3. 固体和纯液体**不写入** Kc 表达式

**🚪 Exit Ticket**：
> "对于反应 2A + B ⇌ C，如果平衡时 [A]=0.2, [B]=0.1, [C]=0.4，求 Kc 的值和单位。"

**📅 下节课预告**：
> "下次我们看 Kp——用分压代替浓度。同样的逻辑，不同的单位。别慌。"

---

## 📊 课堂练习分层设计

| 层级 | 练习内容 | AO | 时长 |
|------|---------|-----|------|
| 🟢 **基础** | Write Kc expressions for 5 given equations | AO1 | 3 min |
| 🟡 **中等** | Calculate Kc from given equilibrium concentrations | AO2 | 5 min |
| 🔴 **挑战** | Given initial amounts and Kc, find equilibrium composition | AO3 | 8 min |

---

## 📖 典型真题方向

| # | 年份/卷号 | 题号 | 考察角度 |
|---|----------|------|---------|
| 1 | Jun 2023 WCH14 | Q17 | Kc 计算 + 温度影响 |
| 2 | Jan 2023 WCH14 | Q16 | Kc 表达式 + 单位 |
| 3 | Oct 2022 WCH14 | Q18 | ICE Table + 平衡组成 |

---

## ✅ 形成性评估

- [x] 口头提问（Cold Call）
- [x] Mini-whiteboard（ICE Table 练习时使用）
- [x] Exit Ticket

**成功标准**：
- [ ] 所有学生能正确写出 Kc 表达式
- [ ] 多数学生能用 ICE Table 完成标准计算
- [ ] 部分学生能从初始量 + Kc 反推平衡组成

---

## 🔀 差异化教学

### 对于需要额外支持的学生

| 支持策略 | 具体实施 |
|---------|---------|
| 词汇支持 | 桌面放 ICE Table 模板卡（含行标题和列标题） |
| 支架 | 提供预印好的 ICE Table 表格，学生只需填入数字 |
| 重点关注 | 特别检查 Change 行的符号方向 |

### 对于需要拓展挑战的学生

| 拓展策略 | 具体实施 |
|---------|---------|
| 深度问题 | "如果反应是 2A ⇌ B + C，初始只有 A，Kc = 4，求分解率"——需要解二次方程 |
| 大学衔接 | 介绍 Qc（Reaction Quotient）与 Kc 的关系——判断反应方向 |

---

## 🔍 课后教师反思

1. ICE Table 的 Change 行符号是最大卡点——下次可以加一个"方向判断"的 prep step
2. Kc vs 平衡位置的区别需要至少强调 3 次才能内化
3. Exit Ticket 达标率目标 ≥ 80%
