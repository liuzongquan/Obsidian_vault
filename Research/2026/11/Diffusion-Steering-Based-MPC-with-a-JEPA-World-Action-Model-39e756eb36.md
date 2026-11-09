---
title: "Diffusion-Steering-Based MPC with a JEPA World Action Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.12407"
tags: ["LeWAM", "JEPA", "世界动作模型"]
---

# Diffusion-Steering-Based MPC with a JEPA World Action Model

提出LeWAM在无解码器JEPA潜空间上联合预测前向、逆向动态与策略，并改进MPC噪声空间规划。

[阅读原文](https://arxiv.org/abs/2610.12407)

## 内容

arXiv:2610.12407v2 Announce Type: replace-cross
Abstract: World action models (WAMs) predict actions and future observations, typically from a reconstruction-based representation that carries noisy, redundant information which can complicate downstream predictions. We introduce LeWAM, a bidirectional transformer for forward, backward, inverse dynamics and policy prediction, on a decoder-free JEPA latent trained end-to-end through all four modes. We see the following benefits: 1) Alignment: linear probes read robot and object state from LeWAM's latent better than from a regular Le World Model (a forward-only JEPA world model), while the latent ignores visual distractors as well as LeWM does and far better than a reconstruction-based WAM. 2) Acting: Closed-loop evaluations of LeWAM match a regular flow-matching policy trained on the same encoder at matched size, while also providing a world model. 3) Planning: Sampling raw actions when planning with WAMs lets MPC exploit dynamics-model inaccuracies; planning in the noise space of the policy head instead improves the closed-loop performance of these WAMs.
