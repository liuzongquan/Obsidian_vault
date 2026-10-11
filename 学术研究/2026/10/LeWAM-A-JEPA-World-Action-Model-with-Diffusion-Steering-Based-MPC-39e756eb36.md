---
title: "LeWAM: A JEPA World Action Model with Diffusion-Steering-Based MPC"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 83
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12407"
tags: ["LeWAM", "JEPA", "世界动作模型"]
---

# LeWAM: A JEPA World Action Model with Diffusion-Steering-Based MPC

提出LeWAM，在无解码器JEPA潜空间上训练双向世界动作模型，并用于MPC规划。

[阅读原文](https://arxiv.org/abs/2610.12407)

## 内容

arXiv:2610.12407v1 Announce Type: cross
Abstract: World action models (WAMs) predict actions and future observations, typically from a reconstruction-based representation that carries noisy, redundant information which can complicate downstream predictions. We introduce LeWAM, a bidirectional transformer for forward, backward, inverse dynamics and policy prediction, on a decoder-free JEPA latent trained end-to-end through all four modes. We see the following benefits: 1) Alignment: linear probes read robot and object state from LeWAM's latent better than from a regular Le World Model (a forward-only JEPA world model), while the latent ignores visual distractors as well as LeWM does and far better than a reconstruction-based WAM. 2) Acting: Closed-loop evaluations of LeWAM match a regular flow-matching policy trained on the same encoder at matched size, while also providing a world model. 3) Planning: Sampling raw actions when planning with WAMs lets MPC exploit dynamics-model inaccuracies; planning in the noise space of the policy head instead improves the closed-loop performance of these WAMs.
