---
title: "Branch and Consolidate: A Unified Recipe for Multi-Teacher On-Policy Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32515"
tags: ["多教师蒸馏", "MOPD", "Qwen3-4B"]
---

# Branch and Consolidate: A Unified Recipe for Multi-Teacher On-Policy Distillation

提出多教师在线策略蒸馏统一配方，在六专家工业场景恢复97.0%平均增益，优于IM-MOPD。

[阅读原文](https://arxiv.org/abs/2611.32515)

## 内容

arXiv:2611.32515v1 Announce Type: cross
Abstract: Specialists post-trained from a shared checkpoint acquire complementary capabilities, and multi-teacher on-policy distillation (MOPD) can consolidate them into a single model. However, we find that existing consolidation methods, from weight merging to MOPD, fall short when specialists diverge substantially from the shared checkpoint, whereas prior studies mostly examine specialists that remain close to it. We present a unified recipe for multimodal MOPD that consolidates such specialists back into the single student they branched from. The recipe specifies initialization, data selection, balanced supervision across teachers, and preservation of existing capabilities for consolidation, together with a targeted refinement stage for capabilities that still lag behind their specialists. In an industrial setting with six specialists, the student closely approaches each specialist in its own domain and surpasses the perception specialist. It recovers 97.0% of their average gain, compared with 79.8% for IM-MOPD. In the fully open five-domain setting with Qwen3-4B, our method recovers 95.7% of the specialists' average gain after consolidation and 97.5% after refinement, compared with 94.1% for IM-MOPD. We further analyze the full pipeline through mechanism ablations and training dynamics, providing practical guidance for diagnosing incomplete consolidation. Code will be released.
