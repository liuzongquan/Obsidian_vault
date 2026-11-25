---
title: "FlowR2A: Learning Reward-to-Action Distribution for Multimodal Driving Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.24231"
tags: ["FlowR2A", "驾驶规划", "流匹配"]
---

# FlowR2A: Learning Reward-to-Action Distribution for Multimodal Driving Planning

提出FlowR2A将仿真奖励作为生成条件，用流匹配学习奖励条件动作分布，在NAVSIM v1/v2达SOTA。

[阅读原文](https://arxiv.org/abs/2606.24231)

## 内容

arXiv:2606.24231v2 Announce Type: replace
Abstract: Multimodal driving planning faces a long-standing tension between two paradigms: scoring-based methods benefit from dense reward supervision but are confined to a fixed action vocabulary, while anchor-based methods generate proposals dynamically yet suffer from sparse supervision constrained to a single ground-truth trajectory. In this work, we propose FlowR2A, which resolves this tension by reframing simulation-based rewards from discriminative targets into generative conditions. By learning the reward-conditioned action distribution from dense trajectory-reward pairs with a flow-matching decoder, FlowR2A unifies the dense supervision of scoring-based methods with the proposal generation of anchor-based methods in a single generative model, forcing the model to internalize the correlation between an action and its outcomes in safety, progress, comfort, and rule compliance. To balance hard safety constraints against soft progress objectives, we introduce fine-grained per-timestep reward conditioning and reward noise augmentation. The generative formulation naturally supports controllable test-time sampling via reward guidance and anchored sampling, producing high-quality proposals. FlowR2A achieves state-of-the-art results on the NAVSIM v1 and v2 benchmarks, with multimodal proposals of substantially higher quality than prior methods.
