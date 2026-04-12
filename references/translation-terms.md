# 网络空间安全论文翻译与术语规范

## 总原则

1. 默认输出中文，但关键术语第一次出现时用 `中文（English）`。
2. 不要把论文中的谨慎表述翻译成更强断言。
3. 优先使用领域内更常见、更不歧义的中文说法。
4. 如果一个术语在中文里没有稳定译法，保留英文并解释。
5. 一旦选定术语译法，在同一份输出中保持一致。

## 容易翻错的词

- security -> 根据上下文翻译为“安全”“安全性”“安全保障”，不要机械统一。
- privacy -> “隐私”，不要翻成“保密性”。
- attack -> “攻击”；exploit -> “利用”或“利用程序”，不能混成一个词。
- robust / robustness -> “鲁棒 / 鲁棒性”，不要直接翻成“稳定”。
- detection -> “检测”；prevention -> “防御/阻止”；mitigation -> “缓解”。
- overhead -> “开销”，根据上下文细化为时间开销、计算开销、通信开销、部署开销。
- assumption -> “假设”；trust assumption -> “信任假设”。
- threat model -> “威胁模型”，不是“威胁模式”。
- adaptive attacker -> “自适应攻击者”，不要弱化成“更强攻击者”。
- benign / malicious -> “良性 / 恶意”。
- soundness -> 在形式化语境通常为“可靠性”或“健全性”，不要随意译成“正确性”。
- completeness -> 视上下文可为“完备性”或“完整性”，需与 integrity 区分。

## 常用术语对照表

| 推荐中文 | English | 使用说明 |
|---|---|---|
| 威胁模型 | threat model | 指攻击者能力、目标、边界与假设 |
| 攻击面 | attack surface | 指可被攻击利用的暴露面 |
| 攻击者能力 | attacker capability | 常与 white-box / black-box 等结合 |
| 信任边界 | trust boundary | 系统中默认可信与不可信的分界 |
| 安全假设 | security assumption | 协议、系统或部署前提 |
| 漏洞 | vulnerability | 指可被利用的缺陷 |
| 利用 | exploit | 作动词或名词时都需按语境处理 |
| 利用链 | exploit chain | 多步利用路径 |
| 概念验证 | proof of concept (poc) | 常缩写为 PoC |
| 模糊测试 | fuzzing | 不建议译成“模糊化测试” |
| 污点分析 | taint analysis | 静态或动态均可 |
| 符号执行 | symbolic execution | |
| 静态分析 | static analysis | |
| 动态分析 | dynamic analysis | |
| 沙箱 | sandbox | |
| 入侵检测 | intrusion detection | |
| 逃逸攻击 | evasion attack | 与规避、绕过相关 |
| 数据投毒 | data poisoning | |
| 后门 | backdoor | |
| 对抗样本 | adversarial example | |
| 对抗训练 | adversarial training | |
| 假阳性 | false positive | |
| 假阴性 | false negative | |
| 精确率 | precision | |
| 召回率 | recall | |
| 调和平均 | f1 score | 可写作 F1 值 |
| 受试者工作特征曲线下面积 | roc-auc | 首次可加英文 |
| pr 曲线下面积 | pr-auc | 首次可加英文 |
| 可信执行环境 | trusted execution environment (tee) | 常直接写 TEE |
| 侧信道 | side channel | |
| 固件 | firmware | |
| 软件供应链 | software supply chain | |
| 依赖混淆 | dependency confusion | |
| 零日漏洞 | zero-day vulnerability | |
| 命令与控制 | command and control (c2) | |
| 恶意软件家族 | malware family | |
| 差分隐私 | differential privacy | |
| 隐私预算 | privacy budget | |
| 联邦学习 | federated learning | |
| 提示注入 | prompt injection | llm 场景常用 |
| 越狱 | jailbreak | llm 场景常用 |
| 检索污染 | retrieval poisoning | rag 或 agent 场景常用 |

## 翻译摘要时的要求

- 先给忠实翻译，再给通俗解释。
- 遇到长难句，优先保留逻辑关系：背景 -> 问题 -> 方法 -> 结果 -> 结论。
- 不省略限制条件，例如 under a realistic threat model、in the black-box setting、with bounded overhead 等。
- 结果描述中，数字、比较对象和条件要同时保留。

## 公式与算法描述的翻译

看到公式时，不要只翻译字面。
要补上三层解释：
1. 这个公式在优化或约束什么。
2. 变量分别代表什么对象。
3. 它的安全含义是什么，例如降低攻击成功率、增加检测灵敏度、控制隐私泄露、限制误报。

## 术语不确定时的处理

如果一个术语可能有多种译法：
- 优先保留英文原词。
- 给出本次采用的中文译法。
- 简要说明为何这样译，避免后文混乱。
