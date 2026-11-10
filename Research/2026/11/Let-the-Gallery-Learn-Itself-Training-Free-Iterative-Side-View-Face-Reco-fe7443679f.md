---
title: "Let the Gallery Learn Itself: Training-Free Iterative Side-View Face Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11391"
tags: ["GSE", "侧脸识别", "免训练"]
---

# Let the Gallery Learn Itself: Training-Free Iterative Side-View Face Recognition

提出免训练Gallery Self-Evolution，通过去重FIFO更新底库，在CFP-FP和IJB-C提升侧脸识别。

[阅读原文](https://arxiv.org/abs/2611.11391)

## 内容

arXiv:2611.11391v1 Announce Type: new
Abstract: What if a face recognition system could learn from every encounter without a single gradient update? We present Gallery Self-Evolution (GSE), a training-free framework where the gallery itself adapts at test time. The core mechanism---dedup-FIFO curation---archives novel appearance samples after successful recognition while permanently locking the enrollment template, bounded at 30 embeddings per identity. On CFP-FP and IJB-C benchmarks, GSE closes the side-view gap by +23 points at 45{\deg} yaw and boosts TAR@FAR=0.001 by +9.4 points, all at CPU-level cost. No retraining. No GPU. Just a gallery that grows smarter every time it meets you.
