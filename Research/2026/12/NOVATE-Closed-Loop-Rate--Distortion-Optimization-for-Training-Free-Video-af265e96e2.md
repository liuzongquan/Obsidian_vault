---
title: "NOVATE: Closed-Loop Rate--Distortion Optimization for Training-Free Video Token Compression"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01353"
tags: ["NOVATE", "视频token压缩", "VideoLLM"]
---

# NOVATE: Closed-Loop Rate--Distortion Optimization for Training-Free Video Token Compression

提出免训练框架NOVATE，将视频token压缩表述为固定预算下特征失真最小化，仅用10%视觉token保留LLaVA-OneVision-7B 98.1%性能。

[阅读原文](https://arxiv.org/abs/2612.01353)

## 内容

arXiv:2612.01353v1 Announce Type: new
Abstract: Video large language models (VideoLLMs) achieve strong video understanding performance, but their dense visual tokens make inference computationally expensive. Existing training-free token compression methods are often limited by inflexible token allocation and inaccurate redundancy estimation. Similar challenges arise in lossy source coding, where rate--distortion optimization guides bit allocation and coding decisions to control information loss under a limited bit budget. Inspired by this principle, we propose \textbf{NOVATE}, a training-free framework that formulates video token compression as feature-distortion minimization under a fixed token budget. Specifically, \textbf{Closed-loop Frame-level Budget Allocation (CFBA)} initializes frame budgets from temporal change and refines them with feedback from the retained history, and \textbf{Distortion-guided Token Selection (DTS)} selects the tokens with the highest omission cost. We evaluate NOVATE on three VideoLLMs and four benchmarks. With only $\mathbf{10\%}$ of the visual tokens, NOVATE preserves $\mathbf{98.1\%}$ and $\mathbf{95.8\%}$ of the original performance of LLaVA-OneVision-7B and LLaVA-Video-7B, the highest among the compared methods.
