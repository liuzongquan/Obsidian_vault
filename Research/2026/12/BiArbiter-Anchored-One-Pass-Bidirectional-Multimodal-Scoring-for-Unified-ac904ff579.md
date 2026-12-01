---
title: "BiArbiter: Anchored One-Pass Bidirectional Multimodal Scoring for Unified Routing, Verification, and Decision-Making"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40421"
tags: ["BiArbiter-4B", "标量读出", "级联路由"]
---

# BiArbiter: Anchored One-Pass Bidirectional Multimodal Scoring for Unified Routing, Verification, and Decision-Making

提出BiArbiter-4B单次双向标量打分，统一路由、排序、验证与多模态选择，1024token下132.6ms。

[阅读原文](https://arxiv.org/abs/2611.40421)

## 内容

arXiv:2611.40421v1 Announce Type: new
Abstract: Knowledge-based pipelines rely on four coupled decision primitives--checker routing, candidate ranking, trajectory verification, and multimodal choice. Current systems either deploy fragmented specialists or invoke generative chain-of-thought judges with multi-second latency and poor score calibration, while naive fine-tuning causes parameter drift and erodes unseen-domain transfer. We propose BiArbiter-4B on hybrid-attention H2O-Lightning-4B, unmasking its eight full-attention layers for bidirectional one-pass scalar readout from two terminal vocabulary rows without autoregressive decoding. Four-stage zero-overlap low-rank adaptation with asymmetric negative gating and L2 parameter anchoring unifies all four primitives in one frozen 4B checkpoint, cutting squared weight drift by 30.6%. At 1,024 tokens, scoring takes 132.6 ms (40.4-80.1 times faster than same-backbone chain-of-thought judging) with native expected calibration error of 0.030-0.043 on routing, research verification, and visual choice. Across 11 benchmarks, it beats the frozen bidirectional base on RewardBench v1 (89.09%), RuVerBench AgenticCoding (65.77%), and InFoBench routing (0.8584 Macro-F1; -75.2% calls), matches base on RewardBench 2, reaches 88.45% on unseen MMBench TEST, resolves 74.47% of held-out SWE-agent issues (-48.4% rollouts), and transfers zero-shot to unseen visual domains with quantified boundaries.
