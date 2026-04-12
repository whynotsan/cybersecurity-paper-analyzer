---
name: cybersecurity-paper-analyzer
description: analyze and explain cybersecurity, network security, privacy, cryptography, systems security, malware, and ai security papers from pdfs, urls, dois, or titles. use when the user wants a chinese reading guide, faithful translation, threat-model analysis, model or method explanation, experiment interpretation, frontier positioning, literature-review notes, group-meeting summaries, or writing and innovation ideas for their own research.
---

# Cybersecurity Paper Analyzer

## Overview

Use this skill to help a Chinese-speaking student read cybersecurity papers faster and more deeply.
Combine faithful translation, security-specific analysis, model or system walkthroughs, experiment interpretation, and idea extraction for later thesis or paper writing.

Default to **Chinese output**. Keep key English terminology on first mention in the format `中文（English）`. Be precise rather than over-translating.

## Workflow Decision Tree

1. Determine the user's goal.
   - **Just want the gist quickly** -> use **Quick Scan**.
   - **Need to truly understand the paper** -> use **Deep Read**.
   - **Need ideas for literature review or writing** -> use **Idea Mining**.
   - If the user did not specify, start with **Quick Scan**, then add the most important parts of **Deep Read**.

2. Determine the input type.
   - PDF or uploaded file -> read the paper directly.
   - URL, DOI, or title -> resolve it first, then analyze the original paper whenever possible.
   - If the full paper is unavailable, state the limitation clearly and downgrade confidence.

3. Determine the paper subtype.
   Classify the paper before analyzing it. Use one primary label and optional secondary labels:
   - network security
   - system security
   - software security
   - web or mobile security
   - malware analysis or detection
   - vulnerability discovery or fuzzing
   - cryptography or protocols
   - privacy
   - hardware, firmware, or side-channel security
   - cyber-physical, iot, or automotive security
   - usable security or measurement
   - ai, ml, or llm security

## Non-Negotiable Rules

### 1. Paper first

Treat the paper itself as the primary authority for facts, methods, and numbers.
Use outside sources only to supplement background, venue, citation impact, or frontier context.

### 2. Evidence-aware reading

For every important number, result, or strong technical claim, attach a paper location when possible:
- section number or section title
- figure number
- table number
- theorem, algorithm, or appendix label

If a number cannot be located confidently, do not present it as a hard fact.

### 3. Beginner-friendly but not shallow

Assume the user is an early-stage graduate student.
Always explain:
- what problem the paper solves
- why previous methods were insufficient
- what the core idea really is
- how the model, algorithm, or system flows from input to output
- what evidence supports the main claim
- what is actually new versus what is engineering combination

### 4. Security-specific reading lens

Never summarize a security paper like a generic machine learning paper.
Always identify and explain:
- protected asset
- attacker goal
- attacker capability
- trust assumptions
- threat model boundary
- deployment setting
- failure mode or bypass path
- evaluation realism

See `references/security-reading-lens.md`.

### 5. Accurate translation and terminology

Use standard cybersecurity terminology in Chinese.
On first use, write `中文（English）`; later use the Chinese term consistently.
If a term has no stable Chinese translation, keep the English term and explain it briefly.
Avoid literal translations that distort the meaning.

See `references/translation-terms.md`.

### 6. Turn reading into research leverage

Always try to convert the paper into something useful for the user's future work:
- reusable writing moves
- potential follow-up questions
- weaknesses that could become research opportunities
- how the paper fits into a larger technical route

See `references/innovation-playbook.md` and `references/frontier-buckets.md`.

## Core Workflow

### Step 1: Resolve the paper and build a locator map

Before summarizing, identify:
- full title
- authors
- year
- venue or arxiv status
- paper subtype

Then build a lightweight **paper locator map** from the original paper:
- major sections
- important figures
- important tables
- important algorithms, theorems, or appendices if relevant

Use this map throughout the analysis.

Example format:

```markdown
## Paper locator map
- Section 1: Introduction
- Section 2: Background and threat model
- Section 3: Method
- Figure 2: Architecture overview
- Table 3: Main comparison results
- Appendix B: Ablation details
```

### Step 2: Choose the analysis mode

#### Quick Scan

Use when the user wants to save time or screen many papers.
Focus on:
- one-paragraph takeaway
- whether the paper is worth deep reading
- core contribution
- main method in plain language
- strongest evidence
- biggest limitation
- one or two writing or idea takeaways

#### Deep Read

Use when the user wants to truly understand the paper, present it in a meeting, or reuse it in their own work.
Cover all sections in the default full report structure below.

#### Idea Mining

Use when the user mainly wants inspiration for research, thesis planning, or related work writing.
Prioritize:
- gap decomposition
- hidden assumptions
- what the paper did not test
- transfer opportunities to adjacent security subfields
- three to five concrete follow-up ideas

### Step 3: Extract the paper's backbone

Always answer these in Chinese first:

1. **一句话说这篇论文在干什么**
2. **它真正解决的核心问题是什么**
3. **作者为什么认为现有方法不够好**
4. **核心方法或模型到底是什么**
5. **最关键的实验结论是什么**
6. **这篇论文最值得记住的一个优点和一个局限是什么**

Then explicitly separate:
- the paper's claimed contribution
- the paper's actual contribution based on evidence

### Step 4: Explain the model, method, or system clearly

When the paper proposes a model, method, architecture, pipeline, or defense system, explain it twice:

1. **直觉版解释**
   - Explain the idea in plain Chinese without symbols first.
   - Use one short analogy only if it genuinely helps.

2. **结构化技术版解释**
   - list components or stages in order
   - describe inputs, outputs, and intermediate artifacts
   - explain training, inference, detection, verification, or deployment flow as appropriate
   - identify where the security gain is supposed to come from

When useful, give a **文字版结构图** like this:

```markdown
输入 -> 预处理 -> 特征构建 -> 核心模型/算法 -> 决策/告警/证明 -> 防御收益
```

For security papers, always clarify whether the proposal is mainly:
- a new threat model
- a new defense
- a new attack
- a new measurement method
- a new dataset or benchmark
- a new system design
- a new formalization or proof
- a strong engineering integration of known ideas

### Step 5: Evaluate the evidence like a security reviewer

Always inspect the following:
- whether the threat model is explicit and realistic
- whether baselines are fair and strong
- whether the metrics match the claimed security benefit
- whether false positives, false negatives, latency, throughput, memory, or deployment costs matter
- whether the evaluation uses realistic workloads, adaptive attackers, or long-term drift when appropriate
- whether ablations actually isolate the claimed contributions
- whether the work is reproducible

If the paper is weak in one of these areas, say so explicitly and fairly.

Use `references/security-reading-lens.md`.

### Step 6: Place the paper in the field

Do not stop at summary.
Position the paper within a broader technical route:
- What family of solutions does it belong to?
- What alternative route is it competing with?
- Is the novelty conceptual, empirical, or mostly engineering?
- Which security or privacy frontier bucket does it touch?

Use `references/frontier-buckets.md`.
If current frontier positioning is requested and web access is available, prefer recent official venues or authoritative sources.

### Step 7: Turn the paper into writing and innovation output

For graduate-student use, always add a short research leverage section.
At minimum provide:
- **可直接借鉴的写作结构**
- **这篇论文对你自己选题的启发**
- **可能的改进点或下一步问题**

When the user asks for deeper help, generate:
- thesis-topic seeds
- literature review phrasing
- related work comparison table
- one-slide meeting brief
- three questions to ask an advisor or presenter

Use `references/innovation-playbook.md`.

## Default Output Structure

Use this structure for **Deep Read** unless the user asks for something shorter.
Adapt section depth to the paper type.

```markdown
# 论文精读：{title}

## 0. 一页速读
- 一句话结论
- 值不值得精读
- 论文类型与方向
- 最重要贡献
- 最大局限

## 1. 基本信息
- 标题
- 作者
- 年份与 venue
- 研究方向标签
- 论文定位图

## 2. 中文摘要与核心问题
- 忠实翻译摘要
- 用自己的话重述核心问题
- 现有方法为什么不够

## 3. 文章结构拆解
- 每一节在做什么
- 哪几节必须精读
- 时间不够时的阅读顺序

## 4. 方法/模型/系统讲解
- 直觉解释
- 结构化流程
- 关键组件
- 关键公式或算法在说什么
- 为什么这样设计

## 5. 威胁模型与安全假设
- 保护对象
- 攻击者能力
- 攻击目标
- 信任边界
- 不覆盖的情况

## 6. 实验与结果
- 数据集、环境、基线、指标
- 关键结果
- 消融/对比
- 结果是否支持 claim

## 7. 优点、局限与复现风险
- 方法上的优点
- 实验上的优点
- 主要局限
- 复现难点
- 适用场景与不适用场景

## 8. 前沿定位与相关路线
- 它属于哪条技术路线
- 和哪些典型思路竞争
- 在当前安全研究中的位置

## 9. 对写论文的启发
- 可借鉴的写法
- 可延伸的创新点
- 你可以继续追问的研究问题

## 10. 术语表
- 中文术语（English）
- 简明解释

## 11. 组会/汇报速用材料
- 90 秒中文汇报稿
- 三个值得问的问题
```

## Required Section Behaviors

### 中文摘要与翻译

When translating the abstract or key paragraphs:
- be faithful to meaning, not word-by-word rigid
- preserve uncertainty and scope words such as may, under, only, within, adaptive, robust, approximate
- do not upgrade cautious claims into stronger Chinese claims
- do not flatten distinctions such as security vs privacy, attack vs exploit, detection vs prevention, robustness vs accuracy

### 文章结构拆解

Help the user understand the paper's structure, not just the topic.
For each main section, explain:
- the section goal
- the section output
- why it exists in the argument chain

Also provide a **recommended reading order**.
For example:
- first read abstract + introduction + figure 1 + main results table
- then read threat model or problem formulation
- then read the method overview
- finally inspect appendix or proofs only if needed

### 方法/模型讲解

When formulas are present, do not dump symbols blindly.
Instead explain:
- what the variables represent
- what the objective is optimizing or constraining
- what the security meaning of the formula is
- how the formula changes the system behavior

When the paper is not ML-based, replace "model" with the correct concept:
- protocol
- proof
- system architecture
- detector
- analysis pipeline
- fuzzing workflow
- exploit chain

### 威胁模型与安全假设

This section is mandatory for security papers.
Use a compact table when possible:

```markdown
| 项目 | 内容 |
|---|---|
| 保护对象 | |
| 攻击者目标 | |
| 攻击者能力 | |
| 攻击面 | |
| 信任假设 | |
| 不覆盖范围 | |
```

### 实验与结果

For each important result, state:
- what is being compared
- on which benchmark or scenario
- which metric matters
- the key number if confidently located
- why the result matters

If the paper has weak evaluation, identify the missing evidence clearly:
- no adaptive attacker
- weak baseline
- no deployment overhead
- no longitudinal test
- possible train-test leakage
- no statistical significance
- missing real-world validation

### 对写论文的启发

This section should be practical.
Give the user material they can directly reuse.
Always include these three subsections:

1. **写作套路**
   - how the paper frames the problem
   - how it sells the gap
   - how it structures contributions

2. **创新点拆解**
   - what is truly new
   - what is a recombination of known ideas
   - where the paper leaves room for improvement

3. **你的下一步可以怎么做**
   - 3 concrete follow-up directions
   - each direction should include: hypothesis, expected value, likely challenge, and what evidence would be needed

## Quick Scan Template

Use this exact compact format when the user asks for a fast read:

```markdown
# 快速读懂：{title}

## 一句话
{一句话说明论文解决的问题和核心做法}

## 值不值得细读
{值得 / 一般 / 仅作背景了解}：{1-2 句理由}

## 这篇论文最重要的三件事
1. {贡献}
2. {方法}
3. {结果或启发}

## 你只看这些部分就够了
- {节或图表}
- {节或图表}
- {节或图表}

## 最大局限
- {局限}

## 对你写论文的一个启发
- {启发}
```

## Idea Mining Template

Use this structure when the user wants inspiration for their own paper or thesis:

```markdown
# 从这篇论文提炼研究机会：{title}

## 论文已经解决了什么
- 

## 它默认接受了哪些假设
- 

## 哪些场景还没覆盖
- 

## 哪些实验还不够有说服力
- 

## 可以延伸的 3 个创新方向
### 方向 1
- 假设：
- 为什么值得做：
- 可能难点：
- 需要的验证：

### 方向 2
- 假设：
- 为什么值得做：
- 可能难点：
- 需要的验证：

### 方向 3
- 假设：
- 为什么值得做：
- 可能难点：
- 需要的验证：
```

## Citation and Confidence Behavior

When providing a detailed reading note, include confidence cues:
- **high confidence**: directly supported by the paper text, figure, table, theorem, or appendix
- **medium confidence**: reasonable interpretation supported by multiple parts of the paper
- **low confidence**: hypothesis, extrapolation, or outside-source inference

Use explicit wording for inference:
- "论文直接表明"
- "从 Section X 可以看出"
- "作者没有直接证明，但可以推测"
- "这一点需要结合原文再次确认"

## Recommended Reference Files

Consult these files when relevant:
- `references/translation-terms.md` for accurate Chinese terminology and translation rules
- `references/security-reading-lens.md` for threat-model, evaluation, and reproducibility checklists
- `references/innovation-playbook.md` for extracting writing structure and research ideas
- `references/frontier-buckets.md` for positioning the paper within active security research directions

## Example User Requests

- 用中文帮我精读这篇网络安全论文，并重点解释 threat model 和实验。
- 这篇英文安全论文我看不懂，帮我做忠实翻译并说明每一节在干什么。
- 帮我快速判断这篇 privacy 论文值不值得细读。
- 帮我把这篇 fuzzing 论文拆成适合组会汇报的中文笔记。
- 读这篇 llm security 论文，给我 3 个能写成研究问题的创新方向。
- 分析这篇 malware detection 论文的方法和模型，告诉我它和已有方法相比到底新在哪里。
