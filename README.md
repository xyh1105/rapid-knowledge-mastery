<div align="center">

# ⚡ Rapid Knowledge Mastery

### 在 AI 时代，把“学过”变成“真正会用”

**Task-first learning · Minimum necessary theory · AI-assisted practice · Evidence-based mastery**

<p>
  <img alt="Codex Skill" src="https://img.shields.io/badge/Codex-Skill-111827?style=flat-square&logo=openai&logoColor=white">
  <img alt="Learning method" src="https://img.shields.io/badge/Learning-Task--First-7C3AED?style=flat-square">
  <img alt="AI assisted" src="https://img.shields.io/badge/AI-Assisted-0F766E?style=flat-square">
  <img alt="Mastery verified" src="https://img.shields.io/badge/Mastery-Evidence--Based-EA580C?style=flat-square">
</p>

<p>
  <a href="#-它解决什么问题">理念</a> ·
  <a href="#-学习闭环">方法</a> ·
  <a href="#-快速开始">开始使用</a> ·
  <a href="#-仓库结构">仓库结构</a>
</p>

</div>

---

> **AI 可以替你回忆语法、搜索资料和生成初稿，但不能替你判断结果是否正确。**<br>
> 这个 Skill 不追求先学完整本教材，而是用真实任务建立最小必要认知，再通过预测、修改、验证与迁移，把知识转化为能力。

## ✦ 它解决什么问题

传统学习常常从完整知识体系开始，投入很久之后才接触真实任务。AI 时代更有效的路径是反过来：先明确要完成的事情，再学习足以理解、使用和验证它的知识。

<table>
  <tr>
    <td width="25%" valign="top">
      <h3>01 · 看懂</h3>
      <p>识别输入、处理过程、输出，以及关键结构之间的关系。</p>
    </td>
    <td width="25%" valign="top">
      <h3>02 · 会用</h3>
      <p>借助 AI 和参考资料，完成一个真实而具体的任务。</p>
    </td>
    <td width="25%" valign="top">
      <h3>03 · 会判断</h3>
      <p>定义验收标准，发现错误，并知道结果为什么可信。</p>
    </td>
    <td width="25%" valign="top">
      <h3>04 · 能迁移</h3>
      <p>面对变化后的场景，仍能调整方法并解释取舍。</p>
    </td>
  </tr>
</table>

## ⟳ 学习闭环

```mermaid
flowchart LR
    A["🎯 真实任务"] --> B["🔮 先做预测"]
    B --> C["🧩 最小模型"]
    C --> D["🛠️ 修改实践"]
    D --> E["🔍 审查 AI 输出"]
    E --> F["✅ 验证结果"]
    F --> G["↗️ 迁移到新场景"]
    G -. 新证据 .-> A

    style A fill:#312e81,color:#fff,stroke:#312e81
    style B fill:#ede9fe,stroke:#7c3aed,color:#2e1065
    style C fill:#ede9fe,stroke:#7c3aed,color:#2e1065
    style D fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    style E fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    style F fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    style G fill:#ffedd5,stroke:#ea580c,color:#7c2d12
```

每轮只引入当前任务真正需要的新知识。学习者不是被动复制 AI 的答案，而是持续提供可观察证据：预测行为、解释逻辑、审查方案、验证结果，再把方法迁移到不同场景。

## ◈ 三种学习深度

| 模式 | 适合场景 | 完成标准 |
| --- | --- | --- |
| **Quick start** | 今天就要上手一项任务 | 能识别结构、在辅助下完成，并执行基本验证 |
| **Working competence** | 将在工作中反复使用 | 能处理代表性任务、排查常见错误并审查 AI 输出 |
| **Deep mastery** | 需要设计、优化或应对陌生问题 | 能解释取舍、迁移模型，并逐步降低对 AI 的依赖 |

> 默认从 Quick start 开始，但不会把“在 AI 帮助下做出来”包装成专家级掌握。

## 🚀 快速开始

### 1. 安装 Skill

将仓库克隆到 Codex Skills 目录：

```bash
git clone https://github.com/xyh1105/rapid-knowledge-mastery.git ~/.codex/skills/rapid-knowledge-mastery
```

Windows PowerShell：

```powershell
git clone https://github.com/xyh1105/rapid-knowledge-mastery.git "$env:USERPROFILE\.codex\skills\rapid-knowledge-mastery"
```

### 2. 发起一次学习任务

```text
Use $rapid-knowledge-mastery to help me master Java through a practical project.
```

也可以直接用中文：

```text
使用 $rapid-knowledge-mastery，帮我在 2 小时内学会看懂并修改一个 Java 后端接口。
我不想背语法，但希望能审查 AI 生成的代码并验证结果。
```

### 3. 你会得到什么

- 一个可观察、可验收的学习目标；
- 围绕真实交付物构建的任务地图；
- 当前阶段真正需要的最小原理；
- 从示范到独立完成的渐进式练习；
- 基于证据而非“感觉懂了”的掌握评估；
- 一项用于检验迁移能力的后续任务。

## 🤝 AI 与学习者如何分工

| AI 可以承担 | 学习者必须掌握 |
| --- | --- |
| 查询语法、生成样例、解释报错 | 明确目标和约束 |
| 提供候选方案和检查建议 | 追踪关键逻辑 |
| 生成初稿和重复性内容 | 比较方案并做出选择 |
| 帮助定位可能的问题 | 定义验收标准、验证结果 |

核心判断很简单：**AI 负责放大执行力，学习者负责方向、判断和责任。**

## ☕ Java 示例

仓库提供了一个完整的 Java 快速上手示例。目标不是“学完 Java”，而是在一次专注学习中做到：

1. 看懂一个小型 Java 方法的输入、条件和返回值；
2. 用自然语言描述新的业务规则；
3. 指导 AI 修改代码，而不是直接复制答案；
4. 检查运算符、阈值和边界条件；
5. 将同一模型迁移到新的计费规则。

查看完整示例：[references/java-example.md](references/java-example.md)

## 📁 仓库结构

```text
rapid-knowledge-mastery/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── learning-loop.md
    ├── assessment-patterns.md
    └── java-example.md
```

| 文件 | 作用 |
| --- | --- |
| [`SKILL.md`](SKILL.md) | Skill 的触发条件、核心原则和主流程 |
| [`agents/openai.yaml`](agents/openai.yaml) | Codex UI 展示信息和默认调用提示 |
| [`references/learning-loop.md`](references/learning-loop.md) | 自适应学习路径、辅助阶梯和状态管理 |
| [`references/assessment-patterns.md`](references/assessment-patterns.md) | 预测、纠错、审查和迁移等评估模式 |
| [`references/java-example.md`](references/java-example.md) | 从目标定义到迁移测试的完整 Java 示例 |

## ✓ 什么才算真正掌握

这个 Skill 不使用“你理解了吗？”作为主要判断依据。能力需要由行为证明：

```text
Exposure → Recognition → Assisted Performance → Independent Verification → Transfer
   接触        识别              辅助完成                 独立验证             迁移
```

当学习者能够在变化后的场景中完成任务、验证结果并解释关键取舍时，才算达到了可迁移的掌握。

---

<div align="center">

### Learn less. Understand enough. Build something real.

<sub>以任务为索引 · 以最小原理为支撑 · 以 AI 为外脑 · 以验证和迁移为标准</sub>

</div>
