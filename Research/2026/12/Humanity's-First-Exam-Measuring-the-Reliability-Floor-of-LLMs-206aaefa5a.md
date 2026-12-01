---
title: "Humanity's First Exam: Measuring the Reliability Floor of LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39374"
tags: ["HFE基准", "可靠性下限", "pass^4"]
---

# Humanity's First Exam: Measuring the Reliability Floor of LLMs

提出含544个基础题的HFE基准，揭示前沿模型高pass@1掩盖的可靠性缺口，平均仅85.8%。

[阅读原文](https://arxiv.org/abs/2611.39374)

## 内容

arXiv:2611.39374v1 Announce Type: new
Abstract: Frontier Large Language Models (LLMs) now achieve breakthrough-level performance across domains such as mathematics, programming, and science. However, these same models can still occasionally fail on elementary tasks that humans can easily solve. We argue this is a byproduct of modern evaluation design. Standard benchmarks typically measure the "ceiling" capability of models via single-shot (pass@1) or multi-sample (pass@k) accuracy on increasingly specialized tasks, hiding deficits in floor reliability. To address this gap, we introduce Humanity's First Exam (HFE), a benchmark consisting of 544 text and multimodal prompts across 20 foundational subcategories. Prompts are organized into four-prompt families, each built from a seed prompt filtered through three overlapping criteria (Simplicity, Relatability, and Shock Value) so that they are easy to explain, straightforward to solve, and surprising when a frontier model fails. Evaluating 18 frontier and fast-tier models from leading providers, we find that high single-shot accuracy masks substantial reliability deficits when models must succeed consistently across repeated rollouts and closely related variants. The top five models reach 96% to 98% pass@1 and 100% family pass@4, yet average only 85.8% on family pass^4 (80.5% to 92.4%), with a 7.6 to 80.1 percentage-point Family Reliability Gap across all 18 models. Remaining failures are heavily concentrated in visual perception (73% of wrong answers), where extra test-time reasoning yields far smaller gains than on text and symbolic tasks. Real-world deployment requires evaluations that enable us to measure and raise the reliability floor, not just the capability ceiling. Therefore, we release the HFE benchmark leaderboard on Kaggle, alongside a stratified ~20% public subset of evaluation prompts.
