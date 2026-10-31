---
title: "Design the Feedback, Not Just the Reward: Environments for Open-Ended Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.27906"
tags: ["开放任务RL", "分层奖励", "Web应用生成"]
---

# Design the Feedback, Not Just the Reward: Environments for Open-Ended Reinforcement Learning

提出开放任务RL框架，用规则锚定评估、分层奖励与token级权重指导Web应用生成。

[阅读原文](https://arxiv.org/abs/2608.27906)

## 内容

arXiv:2608.27906v4 Announce Type: replace
Abstract: Reinforcement learning has advanced large language models on tasks with reliable verifiers, where checking an outcome provides a clear basis for reward. Extending this approach to open-ended tasks requires environments that can both evaluate complex, partially successful outputs and turn these judgments into effective learning guidance. We propose a reinforcement learning framework built around a training environment that integrates human domain knowledge with model reasoning. Human domain knowledge, encoded in rubrics, anchors evaluation to task intent, while model reasoning combined with hierarchical rewards distinguishes complex open-ended outputs and links diagnosed failures to likely responsible output regions. Furthermore, these diagnostic attributions guide token-level weights in the GRPO objective, thereby translating the ambiguous notion of success in open-ended tasks into concrete guidance for policy optimization. We instantiate this framework in interactive web application generation, a representative open-ended generation task. The resulting model achieves an average pass rate of 41.25\% on MiniAppBench and 76.19\% on ArtifactsBench. Ablation studies show the contributions of individual components, while additional out-of-distribution evaluations support transferable gains without degrading performance on other evaluated tasks.
