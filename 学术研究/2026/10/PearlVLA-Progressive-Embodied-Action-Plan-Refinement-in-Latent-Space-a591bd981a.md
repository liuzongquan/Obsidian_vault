---
title: "PearlVLA: Progressive Embodied Action-Plan Refinement in Latent Space"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 80
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.17924"
tags: ["PearlVLA", "潜空间规划", "VLA"]
---

# PearlVLA: Progressive Embodied Action-Plan Refinement in Latent Space

提出PearlVLA，用冻结潜世界模型预测的子目标反馈在潜空间渐进细化动作计划，在LIBERO与RoboCasa上具竞争力。

[阅读原文](https://arxiv.org/abs/2606.17924)

## 内容

arXiv:2606.17924v2 Announce Type: replace-cross
Abstract: Current Vision-Language-Action (VLA) models face a trade-off between efficient action generation and explicit deliberation. Directly decoding actions from vision-language backbone representations enables low-latency control, whereas textual reasoning, pixel-level subgoals, or world-model evaluation of decoded actions can improve planning but incur substantial latency and computational cost. We propose PearlVLA, a VLA framework that progressively refines a VLM-derived latent plan using feedback from the predicted consequence of each intermediate plan. PearlVLA uses a frozen latent world model (LaWM) pretrained on action-free video. At each refinement round, the current plan produces a continuous latent action code, and the LaWM predicts the corresponding latent visual subgoal. A future-guided plan refiner uses this subgoal to update the plan, so each revision reshapes the next LaWM query. After K rounds, the refined plan is passed once to the host policy's action interface to produce an action chunk. We further introduce Causal Refinement-Grouped Process-Reward RL to optimize latent refinement by comparing rewards from the longer-horizon imagined futures of plan edits made at the same refinement state. Experiments on the LIBERO and RoboCasa benchmarks show that PearlVLA performs competitively against strong existing methods.
