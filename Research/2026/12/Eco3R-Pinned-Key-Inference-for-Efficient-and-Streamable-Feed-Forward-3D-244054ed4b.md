---
title: "Eco3R: Pinned-Key Inference for Efficient and Streamable Feed-Forward 3D Reconstruction from Long Videos"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18099"
tags: ["Eco3R", "前馈3D重建", "长视频"]
---

# Eco3R: Pinned-Key Inference for Efficient and Streamable Feed-Forward 3D Reconstruction from Long Videos

用31帧固定关键帧作共享键实现免训练长视频重建，较VGGT提速6.9-16.6倍。

[阅读原文](https://arxiv.org/abs/2611.18099)

## 内容

arXiv:2611.18099v3 Announce Type: replace-cross
Abstract: Feed-forward multi-view Transformers such as VGGT recover camera poses and scene geometry in a single forward pass, but their cross-frame attention scales quadratically with the number of frames, while reconstruction accuracy degrades on long videos. Most existing approaches either approximate attention across all frames under a fixed computational budget or select a small subset of key frames based on their content. We hypothesize that key frames in long videos can be selected independently of video content. Experiments with VGGT and $\pi^3$ support this hypothesis, showing that a small set of uniformly sampled frames can serve as shared keys for all frames. We present Eco3R, a training-free inference framework that constructs a Pinned Key Set of 31 uniformly sampled frames. A pin pass stores their tokens in a Scene Cache, which the remaining frames access in independent batches. This reproduces joint inference with the pinned keys exactly, while maintaining constant computational cost per frame. An Online Stream updates the pinned frames during recording. Six intermediate global blocks of VGGT align the frames and form a reusable alignment module. The Alignment Score uses their attention patterns to detect alignment failures, while Alignment Refocusing mitigates these failures by fine-tuning only these blocks (3.6 GPU hours). Eco3R is compatible with multiple backbones, including VGGT and $\pi^3$, achieving 6.9$\times$ to 16.6$\times$ speedups while maintaining or improving success rates (70% to 82% for VGGT). It reconstructs up to 4,000 frames on a single A100 GPU and streams at 18.6 fps with the lowest online absolute trajectory error.
