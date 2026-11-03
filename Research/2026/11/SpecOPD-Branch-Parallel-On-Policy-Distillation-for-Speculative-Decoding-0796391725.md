---
title: "SpecOPD: Branch-Parallel On-Policy Distillation for Speculative Decoding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02846"
tags: ["SpecOPD", "投机解码", "接受长度+41%"]
---

# SpecOPD: Branch-Parallel On-Policy Distillation for Speculative Decoding

提出分支并行在策略蒸馏SpecOPD，平均接受长度最多提升41.45%，生成加速最多3.56倍。

[阅读原文](https://arxiv.org/abs/2611.02846)

## 内容

arXiv:2611.02846v1 Announce Type: new
Abstract: Speculative decoding (SD) accelerates large language model inference by reducing the sequential cost of token-by-token generation. Advanced SD methods reduce proposal cost with parallel drafters that predict entire blocks in one forward pass, but overall speedup still depends on acceptance length. On-policy distillation (OPD) can push well-trained drafters beyond acceptance-length plateaus, yet conventional pipelines collect supervision through sequential draft-and-verify rollouts. Our key insight is that on-policy supervision need not inherit these dependencies: a draft block can be supervised using only its reference prefix and draft-sampled history. We propose SpecOPD, a branch-parallel OPD framework that parallelizes draft sampling and target supervision across independent branches drawn from the evolving drafter policy at reference anchors. We pack these branches into proposal trees to share target-prefix computation, using tree masks for full attention, branch-consistent indexer groups for sparse attention, and indexed state replay for linear attention to preserve each branch's history. We train the drafter with an E2E-TV surrogate that directly targets acceptance length. Our study spans 8B full-attention (GQA), 27B full-linear (GQA--GDN), and 125B sparse-linear (QSA--GDN) targets, three parallel draft architectures (DFlash, DSpark, and DFlash V2), and four task domains (dialogue, coding, mathematics, and agentic). SpecOPD achieves up to 41.45% higher mean acceptance length, $16.09\times$ supervised-token throughput over sequential-rollout OPD under native configurations, and up to $3.56\times$ generation speedup over autoregressive decoding.
