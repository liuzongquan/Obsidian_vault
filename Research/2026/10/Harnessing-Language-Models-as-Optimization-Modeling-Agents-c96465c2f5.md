---
title: "Harnessing Language Models as Optimization Modeling Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30917"
tags: ["OPTICYCLE", "优化建模", "LLM智能体"]
---

# Harnessing Language Models as Optimization Modeling Agents

提出两个轻量推理编排OPTICYCLE与OPTISTATE，执行引导修订使优化建模准确率最高提升49.46个百分点。

[阅读原文](https://arxiv.org/abs/2610.30917)

## 内容

arXiv:2610.30917v1 Announce Type: new
Abstract: Large language models (LLMs) can translate natural-language optimization problems into solver programs, but reliably producing correct formulations and implementations remains challenging. Existing approaches improve optimization modeling through agentic workflows or task-specific post-training. This raises a practical question: can a lightweight harness using a single model role achieve competitive performance without additional training? We introduce OPTICYCLE and OPTISTATE, two lightweight inference harnesses for optimization modeling, and evaluate them on nine benchmarks comprising 2,634 problems using 11 Qwen variants spanning 0.6B-27B parameters. Our results show that execution-guided revision consistently improves macro accuracy over direct generation for all evaluated models, with gains of up to 49.46 percentage points. Despite their simplicity, both harnesses outperform six adapted agentic workflows in same-model comparisons and four evaluated post-trained optimization models at comparable model sizes, without additional training. Explicit formulation state provides further but model-dependent improvements, suggesting that additional structure is not universally beneficial.
