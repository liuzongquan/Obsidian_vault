---
title: "Enhancing Assessment of Self-Consistency in LLM Explanations using Perturbation Strength"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.30849"
tags: ["自一致性", "扰动强度", "LLM评判"]
---

# Enhancing Assessment of Self-Consistency in LLM Explanations using Perturbation Strength

提出用LLM-as-a-judge统一测量输入与CoT扰动强度，在受控强度下比较解释自一致性，发现输入扰动影响通常更强。

[阅读原文](https://arxiv.org/abs/2609.30849)

## 内容

arXiv:2609.30849v2 Announce Type: replace
Abstract: Prior work has examined the self-consistency of LLM-generated explanations using surface-level perturbation methods. However, the strength of these perturbations is not explicitly measured and controlled. In this work, we propose an LLM-as-a-judge approach to measure perturbation strength in a unified manner across input and CoT perturbations. We then evaluate the self-consistency in explanations generated from various LLMs under controlled strength conditions, ensuring a fair comparison across perturbation types. Experiments show that our proposed LLM-based perturbation strength measure outperforms other embedding- and probability-based approaches and that input perturbations generally affect LLMs more strongly than CoT perturbations. Our work suggests that judgments about a model's self-consistency is fair only within the same perturbation type.
