---
title: "DForkTree: Accelerating Speculative Decoding with Fork-Aware Block Diffusion Draft Trees"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12356"
tags: ["推测解码", "DForkTree", "draft树"]
---

# DForkTree: Accelerating Speculative Decoding with Fork-Aware Block Diffusion Draft Trees

DForkTree以分支自身token重锚定并加入n-gram互信息，比DFlash快41.5%，相对自回归最高加速4.75倍。

[阅读原文](https://arxiv.org/abs/2611.12356)

## 内容

arXiv:2611.12356v1 Announce Type: new
Abstract: Speculative decoding speeds up language models by letting a lightweight drafter propose several future tokens that the target model verifies in parallel. Block diffusion drafters such as DFlash draft a whole block in one forward pass, and DDTree builds a draft tree from their per-position distributions. Each of these distributions assumes that the drafter's own most likely continuation is correct. A tree, however, gains over a chain only on branches that leave this continuation, where the drafter's top-1 accuracy drops from 89% to 18% and its candidate lists miss the right token far more often. When re-run from the fork token, the same drafter is usually correct, so the errors come from the prefix that the distributions condition on rather than from what the drafter knows. We introduce DForkTree, a training-free method that re-anchors each branch on its own tokens. DForkTree adds n-gram statistics from the target model's own outputs to the drafter's scores as pointwise mutual information, weights them more after the fork, and builds the optimal tree under these scores exactly on the GPU. On Qwen3.5-4B and 9B, with all tree methods sharing one drafter, tree pipeline and verifier, DForkTree is the fastest tree method on every benchmark. It is up to 41.5% faster than DFlash and 15.1% faster than DDTree in the same setting, with average speedups of up to 4.75x over autoregressive decoding.
