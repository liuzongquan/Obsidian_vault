---
title: "From Rewarding What Models Say to How They Think: Attention Process Reward Model for LLM Reinforcement Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30627"
tags: ["APRM", "过程奖励", "强化学习"]
---

# From Rewarding What Models Say to How They Think: Attention Process Reward Model for LLM Reinforcement Learning

提出基于隐状态与注意力的过程奖励模型APRM，约4600万参数使pass@8平均提升2.88%。

[阅读原文](https://arxiv.org/abs/2611.30627)

## 内容

arXiv:2611.30627v1 Announce Type: new
Abstract: Reinforcement learning (RL) has become an important component in large language models (LLMs). However, existing RL approaches focus on final outputs or textual solution trajectories, leading to coarse-grained rewards and unreliable reasoning. Such paradigms focus mainly on what the model outputs while overlooking how the model internally reasons. Therefore, can we reward how a model thinks internally rather than merely what it says? We first reveal the problem of textual reward aliasing in existing reward modeling approaches. Motivated by this, we propose the Attention Process Reward Model (APRM), which assigns internal rewards based on hidden states and attention maps to capture high-quality reasoning patterns. With only approximately 46M parameters, APRM is trained using ranking and counterfactual objectives, and its reward guides RL optimization while being periodically updated to handle distribution shifts. Integrated with representative RL methods, APRM achieved an average pass@8 gain of 2.88\%. Our results demonstrate the promise of incorporating internal reasoning signals into RL for LLMs.
