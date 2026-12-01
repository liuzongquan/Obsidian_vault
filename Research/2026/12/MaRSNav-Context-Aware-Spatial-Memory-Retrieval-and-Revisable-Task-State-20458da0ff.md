---
title: "MaRSNav: Context-Aware Spatial Memory Retrieval and Revisable Task State for Continuous Vision-and-Language Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38940"
tags: ["MaRSNav", "视觉语言导航", "空间记忆"]
---

# MaRSNav: Context-Aware Spatial Memory Retrieval and Revisable Task State for Continuous Vision-and-Language Navigation

提出MaRSNav，结合任务条件空间记忆检索与可修正子任务状态，R2R-CE和RxR-CE验证集成功率达65.4%和66.5%。

[阅读原文](https://arxiv.org/abs/2611.38940)

## 内容

arXiv:2611.38940v1 Announce Type: cross
Abstract: Continuous vision-and-language navigation (VLN) re- quires agents to leverage historical spatial information while accurately tracking their progress through multi- step instructions. However, directly incorporating his- torical observations into vision-language models (VLMs) increases input sequence length and self-attention cost, while errors in task-progress estimation can propagate across navigation decisions. To address these challenges, we propose MaRSNav, a unified framework that inte- grates task-conditioned spatial memory retrieval, revis- able subtask tracking, and grounded navigation predic- tion. A frozen geometry encoder constructs external spatial memory from multi-view history, which the VLM retrieves through context-conditioned decoder-level cross-attention. A persistent subtask state tracks navigation progress, with training-time perturbations encouraging correction of in- accurate estimates. Role-specific queries jointly predict image-space waypoints and local trajectories in a single forward pass, supported by auxiliary future-feature super- vision. Trained solely on R2R-CE and RxR-CE navigation demonstrations, without DAgger or additional navigation training data, MaRSNav achieves success rates of 65.4% and 66.5% on their respective val-unseen splits, outper- forming several methods trained with over 10 million ad- ditional samples.
