---
title: "Bayes-Adaptive MDPs for Rollout Allocation to Enhance GRPO Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37429"
tags: ["AdaRoll-GRPO", "rollout分配", "贝叶斯MDP"]
---

# Bayes-Adaptive MDPs for Rollout Allocation to Enhance GRPO Training

提出AdaRoll-GRPO用贝叶斯自适应MDP学习按题目难度分配rollout预算，在固定预算下稳定改进GRPO训练表现。

[阅读原文](https://arxiv.org/abs/2610.37429)

## 内容

arXiv:2610.37429v1 Announce Type: cross
Abstract: Group Relative Policy Optimization (GRPO) has demonstrated strong performance in LLM post-training. However, it allocates a uniform rollout budget to every training question, ignoring variations in question difficulty. As a result, highly difficult questions may receive too few rollouts to generate informative positive reward signals, limiting their contribution to training, while moderately difficult questions often receive more rollouts than necessary. In this work, we formulate the problem of difficulty-aware rollout budget allocation to maximize training utility under the same total rollout budget as standard GRPO. We propose AdaRoll-GRPO, which reformulates rollout allocation as a sequential decision-making problem and leverages a Bayes-adaptive Markov decision process (MDP) to learn an adaptive allocation policy. The learned policy is computed offline and applied during GRPO training without introducing additional online optimization overhead. Extensive experiments on multiple reasoning datasets and LLM architectures demonstrate that AdaRoll-GRPO consistently improves GRPO training performance under a fixed rollout budget, highlighting the effectiveness of adaptive rollout allocation for GRPO in LLM post-training.
