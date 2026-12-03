---
title: "QUOTE: Query-Anchored Unbalanced Optimal Transport for Efficient Video Temporal Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02686"
tags: ["QUOTE", "视频时序定位", "最优传输压缩"]
---

# QUOTE: Query-Anchored Unbalanced Optimal Transport for Efficient Video Temporal Grounding

论文提出免参数的查询锚定非平衡最优传输压缩器QUOTE，将128帧压至576 token即在QVHighlights上超过未压缩16帧基线15.05点。

[阅读原文](https://arxiv.org/abs/2612.02686)

## 内容

arXiv:2612.02686v1 Announce Type: new
Abstract: Dense frame sampling improves temporal coverage for video temporal grounding, yet substantially increases the visual-token cost of video large language models, while query-agnostic compression risks diluting query-relevant evidence under tight budgets. We propose QUOTE, a parameter-free Query-Anchored Unbalanced Optimal Transport compressor integrated into standard projector and LoRA fine-tuning. Within each clip, QUOTE uses query similarity to initialize anchors and source priors, refines anchors with clip features, and merges source tokens via KL-unbalanced transport, whose relaxed marginals reduce the transported mass of poorly matched tokens. We evaluate QUOTE across three benchmarks on LLaVA-NeXT-Video, plus Charades-STA on LLaVA-OneVision and Qwen2.5-VL. On QVHighlights, compressing 128 frames to 576 tokens (3.13% retention) outperforms ToMe by 3.93 test R1-avg points at the same budget, and surpasses the uncompressed 16-frame baseline by 15.05 points using one-quarter as many visual tokens. On Charades-STA, compressing 32 frames to 288 tokens yields a 1.35$\times$ speedup in time to first token and reduces peak GPU memory by 11\% over the uncompressed input.
