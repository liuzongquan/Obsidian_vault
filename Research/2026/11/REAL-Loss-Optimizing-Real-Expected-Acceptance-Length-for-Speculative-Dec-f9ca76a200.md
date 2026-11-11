---
title: "REAL Loss: Optimizing Real Expected Acceptance Length for Speculative Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14399"
tags: ["REAL Loss", "投机解码", "接受长度"]
---

# REAL Loss: Optimizing Real Expected Acceptance Length for Speculative Decoding

推导REAL损失直接优化投机解码期望接受长度，在Qwen3.6-35B上优于WTV等基线，仅改训练损失。

[阅读原文](https://arxiv.org/abs/2611.14399)

## 内容

arXiv:2611.14399v1 Announce Type: cross
Abstract: Speculative decoding accelerates LLM inference by having a draft model propose multiple tokens for the target model to verify in one pass. The speedup is governed by the expected acceptance length (EAL), yet standard training objectives such as cross-entropy, KL divergence, and total variation focus only on distribution matching or single-step overlap. Recent studies instead propose block-level training objectives, aiming to optimize EAL directly. However, these objectives remain surrogates rather than exact formulations of EAL. For example, some average later acceptance over target-distributed continuations rather than the verification branches selected by accepted tokens, introducing a covariance gap that can reverse the gradient direction. We analyze this gap and derive REAL, a real EAL training loss that uses path weights for unbiased estimation and Rao-Blackwellization for variance reduction. In a controlled loss-level comparison with a Qwen3.6-35B-A3B target and a Domino drafter, REAL outperforms WTV, VSD, DBLast, and the static LK baseline on probabilistic serving acceptance length across 9 task subsets and 5 evaluation seeds. These gains require only a change to the training loss, with no modification to the drafter architecture or inference procedure, demonstrating the practicality of real EAL training. A reference implementation of the REAL loss is available at https://github.com/King-ty/speculators/tree/real-loss.
