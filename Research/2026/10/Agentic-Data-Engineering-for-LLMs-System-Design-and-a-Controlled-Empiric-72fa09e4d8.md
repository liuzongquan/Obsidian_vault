---
title: "Agentic Data Engineering for LLMs: System Design and a Controlled Empirical Study"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14238"
tags: ["数据工程", "AI4AI", "智能体"]
---

# Agentic Data Engineering for LLMs: System Design and a Controlled Empirical Study

提出ADE框架，让智能体用累积实验反馈迭代数据工程策略，在AIME25 Pass@32绝对提升13.34%，四个留出基准平均提升5.85%。

[阅读原文](https://arxiv.org/abs/2610.14238)

## 内容

arXiv:2610.14238v1 Announce Type: cross
Abstract: LLM data engineering requires iterative experimentation to determine how data selection, rewards, and curricula affect model learning, making it a natural setting for AI-for-AI (AI4AI) research. Can agents use experimental feedback to progressively improve strategies, and do the resulting strategies improve target-model performance on held-out data? We study how agents use experimental feedback to develop data-engineering strategies under fixed training and evaluation protocols. Our Agentic Data Engineering (ADE) framework lets agents pursue, revise, or combine research directions using cumulative findings. Strategies are selected by in-loop scores and evaluated on held-out benchmarks. Across four tasks-math and code data selection, math reward design, and math curriculum learning-selected strategies achieve absolute gains over generic baselines of up to 13.34% on AIME25 Pass@32 and 5.85% averaged across four held-out benchmarks under fixed training conditions. In-loop scores improve over successive experiments, while held-out trajectories show that later in-loop gains do not always improve generalization. Comparisons of research organization and feedback access favor combining evidence analysis with cumulative findings. Research trajectories show how earlier findings inform strategy revisions and combinations across research directions.
