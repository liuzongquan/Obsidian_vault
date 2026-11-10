---
title: "LUMOS: Tracing Parametric Knowledge from Training Data to Behavioral Outputs in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.02902"
tags: ["LUMOS", "参数知识", "OLMo 2"]
---

# LUMOS: Tracing Parametric Knowledge from Training Data to Behavioral Outputs in LLMs

LUMOS借OLMo 2透明语料追踪知识，发现模型内部高可分地编码稀有事实却难以行为表达。

[阅读原文](https://arxiv.org/abs/2610.02902)

## 内容

arXiv:2610.02902v4 Announce Type: replace
Abstract: Current analyses of LLMs' parametric knowledge are largely output-centric, drawing conclusions about what a model knows without verifying what it was actually trained on. This leaves fundamental questions, such as whether a correct response reflects genuine generalization or rote memorization, grounded in speculation rather than evidence. To resolve these ambiguities, we introduce LUMOS, a diagnostic framework that traces knowledge across training-data exposure, internal representations, and behavioral outputs, leveraging OLMo 2 with its fully transparent training corpus. By grounding analysis in verified exposure, we reveal that models internally encode rare facts with high separability (84%) yet fail to express them behaviorally (54%), though this retrieval gap narrows with scale. Furthermore, when models are asked to self-reflect on their own answers, they perform reliably on trained content (83%) but drop to random-baseline levels (49%) on unseen content. This collapse persists even under chain-of-thought prompting, which inflates confidence signals rather than improving calibration. Collectively, these findings demonstrate that incorporating the training-data axis into LLM evaluation transforms speculative diagnoses into verifiable claims, and we advocate that this axis should be a standard component of knowledge assessment in LLMs.
