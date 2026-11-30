---
title: "G3PO: Leveraging a Hybrid Use of Verifiability and Preference in Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36404"
tags: ["G3PO", "RLVR", "偏好优化"]
---

# G3PO: Leveraging a Hybrid Use of Verifiability and Preference in Reinforcement Learning

论文提出词典序优化的G3PO，先按可验证正确性再按过程奖励模型偏好排序补全，在医疗偏倚评估、医疗推理与数学三任务上优于基线。

[阅读原文](https://arxiv.org/abs/2611.36404)

## 内容

arXiv:2611.36404v1 Announce Type: new
Abstract: Reinforcement Learning with Verifiable Rewards (RLVR) has shown strong performance in eliciting reasoning in LLMs on tasks with deterministic outcomes, while Reinforcement Learning from Human Feedback (RLHF) has remained a viable option for more subjective, reasoning-based tasks. This is especially true when paired with Process Reward Models (PRMs), which are generally trained on human preference data and are increasingly used to shape policy optimisation. However, the two signals are rarely combined beyond a weighted sum, and little work has investigated whether doing so would lead to more stable training signals. To address this gap, we introduce Group verifiability-Prioritised Preference Policy Optimisation (G3PO), a lexicographic policy optimisation strategy that ranks completions first by verifiable correctness and then by PRM preference. We evaluate G3PO on three tasks: Medical Risk of Bias Assessment, Medical Reasoning, and Mathematics. Across these domains, our hybrid strategy is shown to consistently improve on standard baselines as well as domain-specific alternatives, demonstrating that prioritising correctness while preserving preference order yields stronger and more effective training signals.
