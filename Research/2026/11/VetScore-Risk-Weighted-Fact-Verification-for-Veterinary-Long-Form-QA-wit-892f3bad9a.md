---
title: "VetScore: Risk-Weighted Fact Verification for Veterinary Long-Form QA with Citations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.03675"
tags: ["VetScore", "事实核查", "兽医问答"]
---

# VetScore: Risk-Weighted Fact Verification for Veterinary Long-Form QA with Citations

提出VetScore，按危害潜力与引用忠实度分步评估兽医长文本问答，与专家评分高度相关。

[阅读原文](https://arxiv.org/abs/2608.03675)

## 内容

arXiv:2608.03675v2 Announce Type: replace
Abstract: Citation excerpts can be used to increase the reliability of generated outputs and their faithfulness to cited sources, which is especially important in high-stakes domains such as human and veterinary medicine. However, this does not guarantee that generated claims are faithful to the provided excerpts. We present VetScore, a multi-step evaluation method for veterinary long-form question answering, designed to assess how well generated claims are supported by the provided excerpts, weighing this information by each claim's harm potential. VetScore first segments the output and decomposes it into individual claims, then scores each claim with respect to its harm potential, evaluates its faithfulness to source excerpts, and finally calculates the overall risk-adjusted score. We collect an expert-annotated meta-evaluation dataset and apply an item response theory model to analyze the annotators' sensitivity to harm potential and to aggregate their annotations. Evaluating our approach with a range of judge models, we show that it achieves high correlations with veterinary experts while offering explainability across multiple dimensions.
