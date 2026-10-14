---
title: "Benchmarks Are Not Atomic: Composition-Aware LLM Evaluation using BenchHub"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2506.00482"
tags: ["BenchHub", "组合感知评测", "基准分析"]
---

# Benchmarks Are Not Atomic: Composition-Aware LLM Evaluation using BenchHub

提出组合感知评测框架BenchHub，整合54个基准83.9万样本，揭示基准内部构成差异。

[阅读原文](https://arxiv.org/abs/2506.00482)

## 内容

arXiv:2506.00482v2 Announce Type: replace-cross
Abstract: LLM benchmarks are often treated as coherent measurement units, yet they are heterogeneous collections of instances spanning diverse domains, skills, formats, and contexts. As a result, aggregate benchmark scores can conflate model capability with benchmark composition, obscuring what existing benchmarks actually cover. We introduce BenchHub, a composition-aware evaluation framework that represents benchmarks as distributions over instance-level attributes. BenchHub integrates 54 benchmarks comprising 839K samples across 10 languages. It enables researchers to inspect benchmark contents, uncover reusable coverage hidden behind benchmark names, transparently compare benchmarks, and construct controllable evaluation sets for application-aligned model selection. Using BenchHub, we show that similarly motivated benchmarks can differ substantially in internal composition, existing benchmarks often contain reusable coverage beyond their stated purposes, models exhibit fine-grained category-level performance variation hidden by aggregate scores, and model rankings can shift under different reweighting and resampling configurations. Our results motivate evaluation practices that make benchmark composition explicit, inspectable, and controllable.
