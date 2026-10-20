---
title: "Balance-Aware Pivot Selection for Parallel Diffusion LLM Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26040"
tags: ["扩散LM", "并行解码", "BPD"]
---

# Balance-Aware Pivot Selection for Parallel Diffusion LLM Decoding

提出BPD平衡感知解码，优先并行生成区段中心位置，实现对数级解码深度。

[阅读原文](https://arxiv.org/abs/2610.26040)

## 内容

arXiv:2610.26040v1 Announce Type: new
Abstract: Diffusion language models enable parallel token generation, offering a promising alternative to sequential autoregressive decoding. Existing acceleration methods use predictive confidence to enable parallel token commitment while preserving generation quality. However, confidence-based selection prioritizes reliable token predictions without explicitly considering how token positions shape the remaining decoding schedule. Moreover, such ordering does not always reflect inter-token dependencies, suggesting that confidence need not be the sole criterion for token selection. Motivated by this limitation, we propose Balance-Aware Pivot Decoding (BPD), which favors central pivots within contiguous masked intervals and decodes the selected positions in parallel. Balanced pivots yield logarithmic decoding depth in the interval length. Our practical method accounts for model uncertainty by combining confidence-based prefilling with confidence-thresholded center selection. We evaluate the resulting quality-efficiency tradeoff on LLaDA and Dream across five mathematical reasoning, code generation, and instruction-following benchmarks. Our implementation is available at: https://anonymous.4open.science/r/DLM\_random\_pivot-EE62/
