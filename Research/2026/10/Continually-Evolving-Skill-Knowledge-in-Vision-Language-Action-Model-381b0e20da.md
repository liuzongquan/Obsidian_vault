---
title: "Continually Evolving Skill Knowledge in Vision Language Action Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2511.18085"
tags: ["Stellar VLA", "持续学习", "视觉语言动作"]
---

# Continually Evolving Skill Knowledge in Vision Language Action Model

提出Stellar VLA无参数增长的持续模仿学习框架，在LIBERO和双臂实验中验证知识迁移。

[阅读原文](https://arxiv.org/abs/2511.18085)

## 内容

arXiv:2511.18085v5 Announce Type: replace-cross
Abstract: Vision-language-action (VLA) models show promising knowledge accumulation ability through pretraining, yet continual learning remains challenging. Existing continual imitation learning (CIL) methods often require additional parameters or modules, limiting scalability for large VLA models. We propose Stellar VLA, a knowledge-driven CIL framework without parameter growth, featuring two variants: T-Stellar for task-centric modeling and TS-Stellar for hierarchical modeling of reusable skills across tasks. Stellar VLA jointly optimizes task representations and a self-evolving knowledge space, with knowledge-posterior-guided expert routing using knowledge relations and Top-K semantic embeddings for task specialization. Experiments on LIBERO demonstrate strong performance against VLA and CIL baselines with only 1% replay. Dual-arm real-world experiments validate knowledge transfer across embodiments and scenes. TS-Stellar excels in hierarchical manipulation, while visualizations demonstrate knowledge retention and task discovery. Project Website: https://stellarvla.github.io/
