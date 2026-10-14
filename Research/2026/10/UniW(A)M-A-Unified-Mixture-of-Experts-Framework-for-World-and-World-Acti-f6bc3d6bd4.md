---
title: "UniW(A)M: A Unified Mixture-of-Experts Framework for World and World-Action Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18697"
tags: ["UniW(A)M", "混合专家", "世界动作模型"]
---

# UniW(A)M: A Unified Mixture-of-Experts Framework for World and World-Action Models

提出UniW(A)M专家混合框架统一世界模型与世界动作模型，共享专家捕获通用动力学，在LIBERO、RoboTwin 2.0与真机任务上平均成功率88.3%对基线76.7%。

[阅读原文](https://arxiv.org/abs/2610.18697)

## 内容

arXiv:2610.18697v1 Announce Type: cross
Abstract: World models (WMs) and world-action models (WAMs) focus on future world prediction and executable action generation, respectively. Although these models learn shared physical dynamics and interaction semantics from embodied trajectories, they are typically trained in isolation, which restricts knowledge reuse between prediction and control. The central challenge is therefore to develop a unified learning framework that shares these dynamics while preserving the distinct modeling capabilities required by each paradigm.
We propose UniW(A)M, a mixture-of-experts world-(action) model built upon diffusion Transformers that unifies action-conditioned world modeling and diverse WAM variants. Shared experts capture common dynamics, while atomic capability experts are reused across interfaces so that each interface keeps its own conditional pathway. At deployment, a plug-in adaptive interface router (PAIR) learns from a small subset of target-task chunk scenarios to select a suitable WAM interface for each execution chunk, balancing task success and execution efficiency while keeping the backbone frozen.
We evaluate UniW(A)M on LIBERO, RoboTwin 2.0, and three real-world manipulation tasks, where it achieves 88.3% average real-world success versus 76.7% for the strongest baseline. On WorldArena, it leads action-conditioned world modeling on all three tasks. AC-WM co-training contributes to action generation on every action interface and PAIR raises OOD success from 63.3% to 76.7%.
