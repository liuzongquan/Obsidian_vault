---
title: "ReguSim: Evaluating LLM Agent Rule Grounding in Financial Compliance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.19974"
tags: ["ReguSim", "金融合规", "规则落地"]
---

# ReguSim: Evaluating LLM Agent Rule Grounding in Financial Compliance

提出金融合规环境ReguSim与ReguBench，分离陈述推理、实际动作、执行约束与监控证据四类信号。

[阅读原文](https://arxiv.org/abs/2608.19974)

## 内容

arXiv:2608.19974v2 Announce Type: replace
Abstract: LLM agents in financial markets may cite rules yet still submit orders that violate executable constraints or misread surveillance evidence. We introduce ReguSim, a controlled financial-compliance environment, and ReguBench, a target-marked monitoring benchmark, to separate four artifacts: stated reasoning, attempted action, execution enforcement, and monitor evidence. In trader runs with DeepSeek V4 Pro and Gemini 3.5 Flash, visible rules reduce but do not eliminate rejected actions, and incentive or persona framing shifts behavior. A bridge study shows that trader rationales can mislead an independent monitor unless enforcement evidence is shown. In monitoring, simple structured baselines either match or exceed prompt-only LLMs. The results frame financial compliance evaluation as an audit of rule-grounded actions and evidence use, rather than a single compliance score.
