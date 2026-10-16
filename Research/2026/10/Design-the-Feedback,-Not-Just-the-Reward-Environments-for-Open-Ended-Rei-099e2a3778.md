---
title: "Design the Feedback, Not Just the Reward: Environments for Open-Ended Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.27906"
tags: ["开放式RL", "层次奖励", "GRPO"]
---

# Design the Feedback, Not Just the Reward: Environments for Open-Ended Reinforcement Learning

提出为开放式任务设计反馈环境，结合rubric与层次奖励并引导GRPO token权重，Web应用生成达41.25%通过率。

[阅读原文](https://arxiv.org/abs/2608.27906)

## 内容

arXiv:2608.27906v3 Announce Type: replace
Abstract: Reinforcement learning has advanced large language models on tasks with reliable verifiers, where checking an outcome provides a clear basis for reward. Extending this approach to open-ended tasks requires environments that can both evaluate complex, partially successful outputs and turn these judgments into effective learning guidance. We propose a reinforcement learning framework built around a training environment that integrates human domain knowledge with model reasoning. Human domain knowledge, encoded in rubrics, anchors evaluation to task intent, while model reasoning combined with hierarchical rewards distinguishes complex open-ended outputs and links diagnosed failures to likely responsible output regions. Furthermore, these diagnostic attributions guide token-level weights in the GRPO objective, thereby translating the ambiguous notion of success in open-ended tasks into concrete guidance for policy optimization. We instantiate this framework in interactive web application generation, a representative open-ended generation task. The resulting model achieves an average pass rate of 41.25\% on MiniAppBench and 76.19\% on ArtifactsBench. Ablation studies show the contributions of individual components, while additional out-of-distribution evaluations support transferable gains without degrading performance on other evaluated tasks.
