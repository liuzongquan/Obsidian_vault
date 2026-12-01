---
title: "SIEVE: Preserving Cross-Image Evidence via Depth-Aware Token Compression"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00351"
tags: ["SIEVE", "Token压缩", "多图VLM"]
---

# SIEVE: Preserving Cross-Image Evidence via Depth-Aware Token Compression

提出免训练单遍框架SIEVE，联合分配跨图像视觉Token与解码深度，在6.25%预算下多图基准平均表现最佳。

[阅读原文](https://arxiv.org/abs/2611.00351)

## 内容

arXiv:2611.00351v2 Announce Type: replace
Abstract: Multi-image vision-language models (VLMs) incur substantial computation when processing long visual sequences. Compressing these sequences must preserve complementary evidence across images and keep tokens from different images separate. Global selection can underrepresent question-relevant images, and pruning in early decoder layers risks removing relevant content before sufficient multimodal processing, yet existing methods spend most of the budget on these early layers. We propose SIEVE, a training-free, single-pass framework that jointly allocates visual tokens across images and decoder depth. SIEVE first pools each image into a compact spatial grid to reduce early processing cost. It then progressively selects representatives using prompt attention under equal per-image quotas and aggregates unselected tokens into similar representatives from the same image. These operations keep every image represented and its tokens separate from other images, while refining the retained representations. A closed-form schedule sets retention counts to target a prescribed average token budget across decoder layers. Across four VLM backbones, SIEVE achieves the highest average at a 6.25% budget on five multi-image benchmarks and four single-image benchmarks, and the highest mean on two video benchmarks. On LLaVA-OneVision-7B, it outperforms the strongest baseline by 9.96 and 9.03 points at 6.25% and 12.5% budgets, and at 12.5% it exceeds the uncompressed model by 2.01 points with 6.6x fewer prefill FLOPs.
