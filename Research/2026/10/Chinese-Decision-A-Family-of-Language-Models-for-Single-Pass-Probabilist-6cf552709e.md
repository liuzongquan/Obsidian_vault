---
title: "Chinese Decision: A Family of Language Models for Single-Pass Probabilistic Decision-Making"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23170"
tags: ["中文决策", "概率决策", "Qwen3.5"]
---

# Chinese Decision: A Family of Language Models for Single-Pass Probabilistic Decision-Making

发布Chinese Decision中文决策模型系列，单次前向输出候选概率，4B模型在CJ-Bench达85.97%。

[阅读原文](https://arxiv.org/abs/2610.23170)

## 内容

arXiv:2610.23170v2 Announce Type: replace
Abstract: Many language-based applications need a probability distribution over a small set of decisions rather than an open-ended response. We present Chinese Decision, a family of Chinese-language decision models that adapts pretrained causal language models to this interface. Each question is compiled into a shared instruction-and-candidate prompt; a single forward pass reads the final-position logits of the candidate letters and normalizes them over the valid options, without autoregressive answer generation. The interface covers Boolean judgments, categorical choices, and ordinal scores. We report three completed members built on Qwen3.5 0.8B, 2B, and 4B backbones, each trained for one epoch on the same 13.048 million decisions and released with a validation-fitted temperature and a Q8\_0 quantization. On the full 307,900-decision CJ-Bench, the 4B model reaches 85.97% overall accuracy, 75.69% general-domain accuracy, and 84.00% average accuracy across medicine, law, and finance with a single checkpoint, above every reported baseline in each domain, at 1.00% expected calibration error. Between the 2B and 4B members, which share data, objective, and minimum batch, parent-clustered paired bootstrap intervals show gains in all four domains, largest in the two low-resource domains (+8.5 and +7.1 points), whereas the 2B gain over 0.8B in law is not statistically resolved. Analyses of the stored predictions further show that a single global temperature lowers pooled calibration error while worsening some domains, that larger members rank their own errors better for selective prediction, and that merging and quantization each change 0.4-1.1% of top-1 predictions while leaving aggregate metrics nearly unchanged. All comparisons rest on single training runs and imported baselines.
