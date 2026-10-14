---
title: "Preserving Updates in Low-Bit Recurrent State Quantization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15709"
tags: ["低比特量化", "循环状态", "LRB"]
---

# Preserving Updates in Low-Bit Recurrent State Quantization

提出LRB与BDR保持低比特循环状态更新方向，状态内存最高减少5.3倍。

[阅读原文](https://arxiv.org/abs/2610.15709)

## 内容

arXiv:2610.15709v1 Announce Type: cross
Abstract: Linear attention and recurrent models compress past tokens into a fixed-size state that is updated at every step. However, storing these states in high precision incurs substantial memory and bandwidth costs at large batch sizes, motivating low-bit state quantization. Unlike weights and key--value caches, a recurrent state is requantized after every update, so its quantization errors accumulate across steps. Our analysis shows that these errors are highly coherent across steps, so reducing per-step errors alone is insufficient. This coherence arises mainly from small updates that are lost in rounding. To preserve these updates, we intervene both before and at rounding. Before rounding, we propose Low-Rank Bypass (LRB), which accumulates small updates in a compact low-rank buffer and periodically merges its sufficiently large elements into the state. At rounding, we observe that a state element can even move opposite to its update, and such reversals prove particularly harmful. Therefore, we propose Bounded Directional Rounding (BDR), which rounds reversed elements toward their updates without additional storage. Although BDR enlarges the rounding error, it improves the model, suggesting that the direction of an update matters more than its rounding error at a single step. Across Gated DeltaNet, GLA, Mamba2, and RetNet, our training-free method substantially outperforms INT4, while reducing state memory by up to 5.3$\times$ and speeding up decoding by up to 1.9$\times$ relative to FP32 states.
