---
title: "Beyond Type-checking: Towards Holistic Evaluation of Formal Specification Generation"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 75
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.10604"
tags: ["形式规约生成", "SpecGen", "Lean任务"]
---

# Beyond Type-checking: Towards Holistic Evaluation of Formal Specification Generation

构建350个Lean任务的统一数据集与评估框架，揭示完美后置条件仍可能漏掉不可用的输入契约。

[阅读原文](https://arxiv.org/abs/2610.10604)

## 内容

arXiv:2610.10604v1 Announce Type: cross
Abstract: When generating verifiable code, natural language requirements are mapped to machine checked code using LLMs and agentic workflows. A crucial component of this pipeline is specification generation (SpecGen), which produces a formal contract against which an agent can prove implementation correctness. Proof generation can obtain deterministic feedback from a theorem prover, but SpecGen lacks a definitive check that a generated specification captures the user's intent. A checked proof can therefore establish correctness against a specification that misrepresents the intended behaviour. We take a step towards holistic SpecGen evaluation with a unified dataset assembled from $350$ existing Lean tasks, including $189$ from VERINA and $161$ from CLEVER, and a framework covering formal validity, reference similarity and equivalence, and behavioural adequacy. We distinguish acceptance of required inputs from acceptance of valid outputs and rejection of invalid outputs, while making each metric's evidence scope explicit. Across four SpecGen configurations, restricting the generalized tree edit distance (GTED) comparison, a reference similarity measure, to $32$ jointly measurable VERINA tasks changes the VERINA configuration's position from second to fourth in mean similarity, showing the importance of measurement coverage. In an authored control, a specification achieves $100\%$ positive test recall and negative test rejection while accepting $0\%$ of required inputs. This demonstrates that perfect postcondition scores can miss an unusable input contract, motivating separate feedback on input coverage and output constraints.
