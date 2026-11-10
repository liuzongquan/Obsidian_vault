---
title: "Stabilizing MoE Reinforcement Learning by Aligning Training and Inference Routers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.11370"
tags: ["R3", "MoE", "RL稳定"]
---

# Stabilizing MoE Reinforcement Learning by Aligning Training and Inference Routers

R3记录推理引擎的MoE路由分布并在训练中回放，降低训练推理KL差异并防止RL崩溃。

[阅读原文](https://arxiv.org/abs/2510.11370)

## 内容

arXiv:2510.11370v3 Announce Type: replace-cross
Abstract: Reinforcement learning (RL) has emerged as a crucial approach for enhancing the capabilities of large language models. However, in Mixture-of-Experts (MoE) models, the routing mechanism often introduces instability, even leading to catastrophic RL training collapse. We analyze the training-inference consistency of MoE models and identify a notable discrepancy in routing behaviors between the two phases. Moreover, even under identical conditions, the routing framework can yield divergent expert selections across repeated forward passes. To address this foundational inconsistency, we propose Rollout Routing Replay (R3), a method that records routing distributions from the inference engine and replays them during training. R3 significantly reduces training-inference policy KL divergence and mitigates extreme discrepancies without compromising training speed. Extensive experiments on various settings confirm that R3 succeeds in stabilizing RL training, preventing collapse and outperforming methods such as GSPO and TIS. We believe this work can offer a new solution for stabilizing RL in MoE models.
