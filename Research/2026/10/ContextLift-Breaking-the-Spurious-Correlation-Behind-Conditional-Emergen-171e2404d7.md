---
title: "ContextLift: Breaking the Spurious Correlation Behind Conditional Emergent Misalignment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21633"
tags: ["ContextLift", "涌现失准", "反事实增强"]
---

# ContextLift: Breaking the Spurious Correlation Behind Conditional Emergent Misalignment

提出ContextLift反事实增强打破微调域上下文与失准答案的虚假相关，将域线索下失准率从58.2%降至12.8%。

[阅读原文](https://arxiv.org/abs/2610.21633)

## 内容

arXiv:2610.21633v1 Announce Type: new
Abstract: Finetuning a language model on narrowly misaligned data can make it broadly misaligned. Interleaving generic safety data is the most effective known in-training defense, but the misalignment returns as soon as a prompt resembles the finetuning context. We argue that this conditional misalignment is a spurious correlation: in the training mix, the context of the finetuning domain occurs only with misaligned answers, so the model keys its behavior on the context rather than on the request. We propose ContextLift, a counterfactual augmentation that breaks this correlation without any model, labels or knowledge of the domain: half of the interleaved safety rows are duplicated with a context sentence lifted verbatim from a random training prompt, their aligned answer unchanged. On Qwen2.5-7B finetuned on bad security, legal and medical advice, generic interleaving leaves 18.9%, 41.9% and 58.2% misaligned answers under a domain cue; ContextLift reduces this to 2.6%, 6.1% and 12.8% at the same data and compute budget, leaves the narrow task and benign finetuning tasks intact, and works equally when the misaligned rows are a 10% minority of the finetuning set. Code: https://github.com/davidkaczer/contextlift
