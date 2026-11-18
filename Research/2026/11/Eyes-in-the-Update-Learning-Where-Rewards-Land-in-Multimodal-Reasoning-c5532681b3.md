---
title: "Eyes in the Update? Learning Where Rewards Land in Multimodal Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22438"
tags: ["Gaze-RL", "多模态强化学习", "优势分配"]
---

# Eyes in the Update? Learning Where Rewards Land in Multimodal Reasoning

提出Gaze-RL，用内部跨模态几何与局部预测不确定性构造奖励落点场，在保持轨迹总信用不变下重分配token级优势，提升Qwen2.5-VL与InternVL3.5。

[阅读原文](https://arxiv.org/abs/2611.22438)

## 内容

arXiv:2611.22438v1 Announce Type: cross
Abstract: Multimodal post-training has moved from broad instruction tuning toward reinforcement learning for image and video reasoning, where outcome rewards can improve final-answer accuracy. Yet these rewards are assigned to complete generated trajectories, while visual evidence is used only at sparse and uneven positions inside the response. Recent work has begun to make multimodal RL more token-sensitive through grounding signals or external token-level weighting. We ask a more specific question: can the allocation of the same trajectory-level reward be inferred from the model's own multimodal computation, rather than from an auxiliary annotator, perception module, or process label? We propose Gaze-RL, a representation-driven policy optimization method that redistributes completion-level advantage through a latent reward landing field. The field is computed from internal cross-modal geometry and local predictive uncertainty, assigning larger update weight to positions that are both visually anchored and decision-bearing while remaining mean-one, so the total credit of each rollout is preserved and only its positionwise allocation changes. Gaze-RL requires no process supervision, auxiliary perception module, or architectural modification, and improves both Qwen2.5-VL and InternVL3.5 across a broad range of image and video benchmarks.
