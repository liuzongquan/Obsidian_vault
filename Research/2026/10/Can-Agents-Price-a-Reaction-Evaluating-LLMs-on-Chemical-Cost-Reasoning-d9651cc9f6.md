---
title: "Can Agents Price a Reaction? Evaluating LLMs on Chemical Cost Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.07251"
tags: ["ChemCost", "化学成本推理", "工具智能体"]
---

# Can Agents Price a Reaction? Evaluating LLMs on Chemical Cost Reasoning

提出ChemCost基准，评估LLM智能体在化学采购成本估计中的工具使用，最强模型仅达50.6%准确率。

[阅读原文](https://arxiv.org/abs/2605.07251)

## 内容

arXiv:2605.07251v2 Announce Type: replace
Abstract: Large Language Models (LLMs) have become increasingly capable as tool-using agents, with benchmarks spanning diverse general agentic tasks. Yet rigorous evaluation of scientific tool use remains limited. In chemistry, recent agents can plan syntheses and invoke domain-specific tools, but evaluations often rely on curated demonstrations, expert assessment, or LLM-as-judge scoring rather than exact, judge-free ground truth. We address this gap with chemical procurement cost estimation, a practical task in which an agent must ground chemical identities, retrieve supplier quotes, select valid purchasable packs, normalize quantities, and compute cost from a reaction description. We introduce ChemCost, a benchmark of 1,427 evaluable reactions grounded to a frozen pricing snapshot covering 2,261 chemicals and 230,775 supplier quotes, supporting scalar scoring and stage-level diagnosis of grounding, retrieval, procurement, and arithmetic failures. To evaluate robustness, we further construct controlled noise-injected views that perturb chemical aliases, quantity expressions, missing fields, and input formatting. Experiments with frontier, open-weight, and chemistry-specialized LLM agents show that tool access is necessary but insufficient for solving the task. The strongest agents reach only 50.6% accuracy within 25% relative error on clean inputs and degrade substantially with realistic noise. Stage-level analysis further shows that failures arise from brittle parsing, ineffective evidence integration, invalid pack selection, and non-convergent tool use.
