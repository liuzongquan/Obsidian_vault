---
title: "Block Diffusion for Longitudinal EHR: Accuracy, Efficiency, and Representation Trade-offs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29533"
tags: ["块扩散", "电子病历", "块大小8"]
---

# Block Diffusion for Longitudinal EHR: Accuracy, Efficiency, and Representation Trade-offs

在MIMIC-IV上比较块式掩码扩散与自回归模型，B=8配置推理快约1.43倍，线性探针显示临床表征质量接近。

[阅读原文](https://arxiv.org/abs/2610.29533)

## 内容

arXiv:2610.29533v1 Announce Type: cross
Abstract: Autoregressive (AR) models have proved effective for zero-shot prediction from longitudinal electronic health records, but impose strictly sequential generation on trajectories containing temporally clustered and interdependent clinical events. We investigate block-based masked diffusion (BD) as an alternative on MIMIC-IV under matched tokenisation, context length, model capacity, and evaluation conditions. Across block sizes, BD exhibits a clear quality--efficiency trade-off, with small-block configurations retaining much of the predictive performance of AR while enabling substantially faster inference. A representative $B{=}8$ configuration achieves approximately $1.43\times$ faster evaluation. Although generative rollout remains below AR in most settings, frozen linear probes on BD and AR representations achieve near-identical performance across clinical prediction tasks, indicating that BD learns comparably informative clinical representations. Increasing the denoising budget yields diminishing returns, while alternative decoding strategies provide limited gains. Overall, our results show that block diffusion is a viable and computationally attractive approach to longitudinal EHR modelling, with further improvements in iterative decoding offering a promising route toward closing the remaining generative performance gap.
