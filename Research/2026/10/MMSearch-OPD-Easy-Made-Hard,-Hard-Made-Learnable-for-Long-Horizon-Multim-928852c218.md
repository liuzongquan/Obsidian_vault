---
title: "MMSearch-OPD: Easy Made Hard, Hard Made Learnable for Long-Horizon Multimodal Search Agents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22240"
tags: ["MMSearch-OPD", "多模态搜索", "强化学习"]
---

# MMSearch-OPD: Easy Made Hard, Hard Made Learnable for Long-Horizon Multimodal Search Agents

论文提出MMSearch-OPD，结合数据精炼、强化学习与在线蒸馏训练长程多模态搜索agent。

[阅读原文](https://arxiv.org/abs/2610.22240)

## 内容

arXiv:2610.22240v1 Announce Type: new
Abstract: Multimodal deep search is moving from short queries to long-horizon investigations that continually acquire evidence. However, training such agents remains constrained by limited challenging training questions and insufficient process feedback.
We introduce MMSearch-OPD, combining controllable data refinement with joint reinforcement learning (RL) and on-policy distillation (OPD). Our Refine pipeline performs targeted expansion of reasoning chains derived from existing simple multimodal questions. Parameterized transformations control search depth and cross-modal evidence requirements while reusing existing image--question pairs. For training, answer rewards and lightweight behavior penalties guide RL, while the reward gap modulates token-level teacher guidance on imperfect student trajectories. An exponentially decaying distillation coefficient reduces teacher dependence as training proceeds.
Experiments show gains from data refinement and further improvements from joint training after SFT, indicating stronger long-horizon multimodal deep search capabilities.
