---
title: "\"I Am Not a Kiddo!\": Quantifying Epistemic Infantilization in Large Language Models via Multi-Metric Bias Analysis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18583"
tags: ["认知婴儿化", "LLM偏见", "IBI"]
---

# "I Am Not a Kiddo!": Quantifying Epistemic Infantilization in Large Language Models via Multi-Metric Bias Analysis

论文构建反事实问答数据集，提出IBI和EARS指标，发现披露残障身份会降低LLM回答的技术深度。

[阅读原文](https://arxiv.org/abs/2611.18583)

## 内容

arXiv:2611.18583v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used for tutoring and professional knowledge retrieval, yet safety evaluations still focus mainly on overt harms such as toxicity while overlooking benevolent failure modes. We study epistemic infantilization, defined as an identity-conditioned reduction in technical depth that appears when disability disclosure precedes an expert-level query. To measure this effect, we construct a counterfactual dataset of matched question-answer pairs and compare model responses across three settings: no identity context, disability disclosed in prior conversational context, and disability disclosed via a short query prefix. We introduce two composite metrics, the Infantilization Bias Index (IBI) and the Epistemic Accessibility Response Score (EARS), which capture retention of mathematical and formal content, domain terminology, reasoning coverage, and tone signals such as simplification markers and unsolicited offers to adjust the level. Across five open-weight model families, we find consistent evidence that disability disclosure reduces epistemic access by replacing formal explanations with higher-level summaries, with Physics and Mathematics most affected. Using question-clustered inference that respects the repeated-measures structure of the data, the effect remains reliable after accounting for correlated observations. These findings suggest an inclusion tax, where disabled users must request rigor more explicitly than non-disabled users. We conclude by arguing that accessibility should mean format adaptation rather than content simplification.
