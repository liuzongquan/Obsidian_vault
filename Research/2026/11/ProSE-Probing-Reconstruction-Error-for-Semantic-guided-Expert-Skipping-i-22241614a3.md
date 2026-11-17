---
title: "ProSE: Probing Reconstruction Error for Semantic-guided Expert Skipping in MoE-MLLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20885"
tags: ["ProSE", "专家跳过", "MoE-MLLM"]
---

# ProSE: Probing Reconstruction Error for Semantic-guided Expert Skipping in MoE-MLLMs

用层级重建误差校准MoE层跳过阈值，跳过83%专家仍保96%性能，预填充提速1.7倍。

[阅读原文](https://arxiv.org/abs/2611.20885)

## 内容

arXiv:2611.20885v1 Announce Type: new
Abstract: Mixture-of-Experts Multimodal Large Language Models (MoE-MLLMs) offer scalable inference through sparse expert activation, yet substantial computational redundancy remains among the activated experts. Existing expert skipping methods typically calibrate thresholds based on target skipping ratios or final-output divergence, overlooking the accumulation of skipping-induced error across layers and the varying semantic importance of individual tokens. To address that, we propose ProSE, a training-free, semantic-guided expert skipping framework that probes layer-wise reconstruction error to promote representation consistency compared with default activation. Specifically, we construct query-aware semantic masks to identify salient visual tokens and progressively calibrate modality-specific skipping thresholds for each MoE layer. By minimizing masked reconstruction error under a given budget, ProSE maintains semantic consistency after skipping and allows adaptive expert allocation under limited activation budgets. Extensive experiments on 9 benchmarks demonstrate consistent improvements on average over existing expert skipping methods, particularly under aggressive skipping settings. ProSE maintains over 96\% performance on KimiVL-A3B-Inst with 83\% expert skipping and accelerates prefilling by $1.7\times$.
