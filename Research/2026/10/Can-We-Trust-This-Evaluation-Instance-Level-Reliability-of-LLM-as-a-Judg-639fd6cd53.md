---
title: "Can We Trust This Evaluation? Instance-Level Reliability of LLM-as-a-Judge"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14029"
tags: ["SCUR", "LLM裁判", "实例级可靠性"]
---

# Can We Trust This Evaluation? Instance-Level Reliability of LLM-as-a-Judge

提出无需标签的SCUR方法，基于裁判面板行为用隐测量模型导出不确定性、测量交叉熵与扰动敏感三信号，在五个基准上更有效识别高共识风险样本。

[阅读原文](https://arxiv.org/abs/2610.14029)

## 内容

arXiv:2610.14029v1 Announce Type: cross
Abstract: LLM-as-a-judge evaluation commonly aggregates multiple judges' decisions into a majority vote, yet this panel decision process does not guarantee that the evaluation of an individual item is reliable. We propose Structured Cross-fitted Uncertainty Risk (SCUR), a label-free approach for estimating instance-level evaluation reliability based on the judge panel's behavior. A latent measurement model serves as the backbone for measurement system analysis, from which SCUR derives three complementary signals capturing panel uncertainty, measurement cross-entropy, and perturbation sensitivity. These three sources of evidence are combined into a risk score. We evaluate the SCUR approach on five real-world benchmarks using majority-vote error ranking, selective trust, and risk stratification. Furthermore, we show our approach to be more effective at detecting high-consensus risk items, which are the blind spots for many other LLM-as-a-judge evaluation methods.
