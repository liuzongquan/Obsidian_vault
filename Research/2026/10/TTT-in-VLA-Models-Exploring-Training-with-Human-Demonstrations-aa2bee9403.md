---
title: "TTT in VLA Models: Exploring Training with Human Demonstrations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32094"
tags: ["TTT", "VLA", "人类示教"]
---

# TTT in VLA Models: Exploring Training with Human Demonstrations

将测试时训练引入InternVLA-A1与Pi0.5，实验显示当前规模下示教条件选择未获一致提升。

[阅读原文](https://arxiv.org/abs/2610.32094)

## 内容

arXiv:2610.32094v1 Announce Type: cross
Abstract: Long-horizon robot tasks require retaining and using past information. We integrate Test-Time Training (TTT), which stores context in fast weights, into InternVLA-A1 and Pi0.5 to study action generation conditioned on human demonstrations through training on paired demonstrations and robot trajectories. We implement memory transfer between the two phases and truncated backpropagation, and examine training objectives, gradient coverage, and contrastive regularization across video, short-video, and single-frame cue tasks. In our experiments, adding TTT and training on paired data at the current scale did not lead to consistent target selection based on demonstrations. Under the tested settings, shorter sequences, full trajectory gradient connectivity, and contrastive regularization did not clearly improve responsiveness to demonstrations. When demonstrations were reduced to single-frame cues, real-robot execution still showed a preference for cups at fixed positions. We document the implementation, training configurations, and observations to support further inspection and replication.
