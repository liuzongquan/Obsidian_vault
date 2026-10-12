---
title: "Knowing When to Stop: Efficient Context Processing via Latent Sufficiency Signals"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2502.01025"
tags: ["动态截断", "充分性信号", "上下文效率"]
---

# Knowing When to Stop: Efficient Context Processing via Latent Sufficiency Signals

提出动态上下文截断方法，利用注意力头中的充分性信号自终止处理，六数据集准确率提升3.4%且token减少1.33倍。

[阅读原文](https://arxiv.org/abs/2502.01025)

## 内容

arXiv:2502.01025v4 Announce Type: replace
Abstract: Large language models (LLMs) process entire input contexts indiscriminately, which is inefficient when the information required to answer a query is localized within the context. We present dynamic context cutoff, a novel method enabling LLMs to self-terminate processing upon acquiring sufficient task-relevant information. Through analysis of model internals, we discover that specific attention heads inherently encode "sufficiency signals" -- detectable through lightweight classifiers -- that predict when critical information has been processed. This reveals a new efficiency paradigm: models' internal understanding naturally dictates processing needs rather than external compression heuristics. Comprehensive experiments across six QA datasets (up to 40K tokens) with three model families (LLaMA/Qwen/Mistral, 1B-70B) demonstrate 3.4% accuracy improvement while achieving 1.33x token reduction on average. Furthermore, our method demonstrates superior performance compared to other context efficiency methods at equivalent token reduction rates. Additionally, we observe an emergent scaling phenomenon: while smaller models require probing for sufficiency detection, larger models exhibit intrinsic self-assessment capabilities through prompting.
