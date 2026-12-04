---
title: "Learning Reusable Actions from Demonstrations via Sparse Coding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05023"
tags: ["稀疏编码", "LoRA字典", "动作复用"]
---

# Learning Reusable Actions from Demonstrations via Sparse Coding

借鉴K-SVD用稀疏编码从示教中学习可复用动作组件，以轻量LoRA适配器字典和路由器组合出新任务行为。

[阅读原文](https://arxiv.org/abs/2612.05023)

## 内容

arXiv:2612.05023v1 Announce Type: cross
Abstract: Existing generalist robot policies learn diverse behaviors through task-conditioned behavior cloning but often require extensive demonstrations. In contrast, tool-based approaches enable explicit action reuse but rely on predefined action primitives. In this work, we bridge these two paradigms by learning reusable action components directly from demonstrations via sparse coding. Rather than explicitly defining primitives in the action space, we represent behaviors in the parameter space as sparse combinations of lightweight LoRA adapters. Inspired by K-SVD and its use of redundant dictionaries for sparse representation, we introduce a principled framework that learns a dictionary of reusable action adapters and a router that selectively composes them. This framework enables robot policies to generalize to novel tasks by recombining previously learned action components.
