---
title: "Generalising from Self-Produced Data: Model Training Beyond Human Constraints"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2504.04711"
tags: ["自产数据", "模型自训练", "GRPO"]
---

# Generalising from Self-Produced Data: Model Training Beyond Human Constraints

提出AI模型通过环境交互自主生成并验证知识，以不可博弈数值奖励引导学习，减少人工基准依赖。

[阅读原文](https://arxiv.org/abs/2504.04711)

## 内容

arXiv:2504.04711v3 Announce Type: replace
Abstract: Current large language models (LLMs) are constrained by human-derived training data and limited by a single level of abstraction that impedes definitive truth judgments. This paper introduces a novel framework in which AI models autonomously generate and validate new knowledge through direct interaction with their environment. Central to this approach is an unbounded, ungamable numeric reward - such as annexed disk space or follower count - that guides learning without requiring human benchmarks. AI agents iteratively generate strategies and executable code to maximize this metric, with successful outcomes forming the basis for self-retraining and incremental generalisation. To mitigate model collapse and the warm start problem, the framework emphasizes empirical validation over textual similarity and supports fine-tuning via GRPO. The system architecture employs modular agents for environment analysis, strategy generation, and code synthesis, enabling scalable experimentation. This work outlines a pathway toward self-improving AI systems capable of advancing beyond human-imposed constraints toward autonomous general intelligence.
