---
title: "Value-Rectified Distillation for Flow-based Offline Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29075"
tags: ["VRD", "离线强化学习", "流匹配蒸馏"]
---

# Value-Rectified Distillation for Flow-based Offline Reinforcement Learning

提出价值矫正蒸馏VRD解决流匹配行为策略蒸馏中的OOD模式平均问题，在D4RL、OGBench等多模态数据上优于基线。

[阅读原文](https://arxiv.org/abs/2610.29075)

## 内容

arXiv:2610.29075v1 Announce Type: cross
Abstract: We aim to address the problem of Out-of-Distribution (OOD) Mode Averaging, a critical problem that emerges when distilling Flow Matching (FM) based behavior policies in offline Reinforcement Learning (RL): When learning over multi-modal datasets, standard distillation inadvertently forces the policy to interpolate across different behavioral modes, causing the generated actions to collapse into invalid, OOD regions. To resolve this, we propose Value-Rectified Distillation (VRD), a novel framework that reformulates offline policy distillation as a value-guided generative trajectory alignment problem. By employing a dynamic coupling mechanism, VRD actively rectifies flow dynamics to explicitly decouple distinct behavioral modes, cleanly isolating high-value actions. Specifically, we instantiate VRD through two complementary algorithms: VRD-Q, which utilizes value-quantile behavior distillation to statistically filter out low-value behaviors, and VRD-R, which reorganizes the latent space to geometrically isolate high-value generative trajectories from the FM-based behavior policy. Extensive empirical evaluations demonstrate that VRD improves existing generative baselines across diverse continuous control and planning tasks on the D4RL, OGBench, and Minari benchmarks, especially over those multi-modal, non-expert datasets.
