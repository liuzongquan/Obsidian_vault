---
title: "DiMOS: Doob-Guided Inference-Time Multi-Objective Search for Scientific Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.05808"
tags: ["DiMOS", "扩散模型引导", "科学设计"]
---

# DiMOS: Doob-Guided Inference-Time Multi-Objective Search for Scientific Design

提出免训练多目标科学设计框架DiMOS，用Doob引导局部重采样与预算高效轨迹搜索，在DNA、蛋白与RNA六任务上联合成功率最高。

[阅读原文](https://arxiv.org/abs/2610.05808)

## 内容

arXiv:2610.05808v2 Announce Type: replace
Abstract: Scientific design often requires jointly satisfying multiple objectives and constraints. Pretrained masked diffusion models provide a generative foundation for this task, but fine-tuning them to meet these objectives and constraints incurs additional training costs, motivating inference-time guidance with frozen models. However, such guidance faces two challenges: pass-or-fail constraints and black-box reward models may provide no useful gradients, while jointly satisfying multiple requirements can leave a small feasible region, making feasible designs difficult to find within a limited inference budget. To address these challenges, we introduce DiMOS, a training-free framework for multi-objective scientific design. Using joint rewards from candidate completions, DiMOS performs approximate Doob-guided local resampling without requiring reward gradients. To allocate computation efficiently, it uses budget-efficient trajectory search to focus computation on promising continuations. Across six DNA, protein, and RNA tasks, DiMOS attains the highest joint success rate at comparable generation times, up to $1.98\times$ the strongest baseline on DNA and protein, while maintaining high sequence uniqueness and naturalness.
