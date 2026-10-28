---
title: "LineageMark: Multi-user White-box Watermarking for Contribution Tracing in Model Derivation Chains"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.17123"
tags: ["LineageMark", "模型水印", "衍生链溯源"]
---

# LineageMark: Multi-user White-box Watermarking for Contribution Tracing in Model Derivation Chains

提出多用户白盒水印框架LineageMark，在模型多阶段衍生与增量更新下保持溯源鲁棒性。

[阅读原文](https://arxiv.org/abs/2606.17123)

## 内容

arXiv:2606.17123v2 Announce Type: replace-cross
Abstract: In open large language model (LLM) ecosystems, models are frequently adapted across multiple domains and applications, forming multi-stage derivation chains. Consequently, tracking and verifying historical contributions is essential for model provenance and intellectual property protection. However, existing watermarking methods are mainly designed for single-user, one-time embeddings, often fail under repeated model derivation and incremental updates. To address this problem, we propose LineageMark, a multi-user white-box watermarking framework for model derivation chains. The framework encodes watermarks in model parameters using a projection-based approach. Stable carriers are first selected to reduce sensitivity to model changes, each watermark bit is then represented as a projection statistic over these carriers. Additional watermark insertions introduce only bounded perturbations in the projection space, and margin constraints are used to maintain signal integrity. We evaluate the effectiveness of LineageMark in multi-stage model derivation chains. Experimental results show that LineageMark preserves contributor watermarks across multi-stage derivation and supports incremental multi-user watermark insertion. Furthermore, it exhibits robustness against perturbations such as re-watermarking, fine-tuning, quantization, and pruning.
