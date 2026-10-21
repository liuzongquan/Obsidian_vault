---
title: "Balance-Aware Pivot Selection for Parallel Diffusion LLM Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26040"
tags: ["BPD", "扩散LLM", "并行解码"]
---

# Balance-Aware Pivot Selection for Parallel Diffusion LLM Decoding

提出BPD解码策略，优先在连续掩码区间选取中心支点并行解码，在LLaDA与Dream的五个推理与代码基准上评估质量效率权衡。

[阅读原文](https://arxiv.org/abs/2610.26040)

## 内容

arXiv:2610.26040v1 Announce Type: new
Abstract: Diffusion language models enable parallel token generation, offering a promising alternative to sequential autoregressive decoding. Existing acceleration methods use predictive confidence to enable parallel token commitment while preserving generation quality. However, confidence-based selection prioritizes reliable token predictions without explicitly considering how token positions shape the remaining decoding schedule. Moreover, such ordering does not always reflect inter-token dependencies, suggesting that confidence need not be the sole criterion for token selection. Motivated by this limitation, we propose Balance-Aware Pivot Decoding (BPD), which favors central pivots within contiguous masked intervals and decodes the selected positions in parallel. Balanced pivots yield logarithmic decoding depth in the interval length. Our practical method accounts for model uncertainty by combining confidence-based prefilling with confidence-thresholded center selection. We evaluate the resulting quality-efficiency tradeoff on LLaDA and Dream across five mathematical reasoning, code generation, and instruction-following benchmarks. Our implementation is available at: https://anonymous.4open.science/r/DLM\_random\_pivot-EE62/
