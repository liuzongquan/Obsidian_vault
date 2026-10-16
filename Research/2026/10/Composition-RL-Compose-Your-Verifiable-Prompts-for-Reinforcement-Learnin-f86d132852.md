---
title: "Composition-RL: Compose Your Verifiable Prompts for Reinforcement Learning of Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.12036"
tags: ["Compose-RL", "可验证奖励", "数据增强"]
---

# Composition-RL: Compose Your Verifiable Prompts for Reinforcement Learning of Large Language Models

提出Composition-RL，通过组合已有提示缓解pass-rate-1瓶颈，提升4B到30B模型推理能力。

[阅读原文](https://arxiv.org/abs/2602.12036)

## 内容

arXiv:2602.12036v3 Announce Type: replace
Abstract: Large-scale verifiable prompts underpin the success of Reinforcement Learning with Verifiable Rewards (RLVR), but they contain many uninformative examples and are costly to expand further. Recent studies focus on better exploiting limited training data by prioritizing hard prompts whose rollout pass rate is 0. However, easy prompts with a pass rate of 1 also become increasingly prevalent as training progresses, thereby reducing the effective data size. To mitigate this, we propose Composition-RL, an offline data-augmentation approach that composes existing prompts before RL to address the pass-rate-1 bottleneck without modifying the RL optimizer. The composed dataset is generated and verified once from the fixed source pool and then used for RL training. Extensive experiments across model sizes from 4B to 30B show that Composition-RL consistently improves reasoning capability over RL trained on the original dataset. Performance can be further boosted with a curriculum variant of Composition-RL that gradually increases compositional depth over training. Additionally, Composition-RL enables more effective cross-domain RL by composing prompts drawn from different domains. All our code, data, and models are publicly available to facilitate future research.
