---
title: "From Quantity to Quality: Cross-Domain Spatial-Temporal Imputation for Water Quality Data with Missing Values"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04786"
tags: ["水质插补", "跨域扩散", "时空图网络"]
---

# From Quantity to Quality: Cross-Domain Spatial-Temporal Imputation for Water Quality Data with Missing Values

提出跨域扩散模型，用稠密水量数据知识迁移填补稀疏水质指标，在块状缺失下提升最明显。

[阅读原文](https://arxiv.org/abs/2612.04786)

## 内容

arXiv:2612.04786v1 Announce Type: cross
Abstract: Hydrological systems routinely monitor both water quantity data (e.g., daily discharge) and water quality data (e.g., nutrient concentrations) at the same set of stations. These indicators share a common spatial topology but differ in temporal dynamics and data completeness: quantity data are densely recorded, whereas quality data are sparse due to measurement difficulties or costs. This raises a key research problem: imputing sparsely observed water quality indicators (i.e., target domain) by transferring knowledge from abundant water quantity indicators (i.e., source domain). Existing spatial-temporal imputation methods are typically trained independently for each indicator, failing to explicitly leverage the shared spatial topology or adapt to target-specific temporal dynamics. We propose a cross-domain diffusion model for spatial-temporal imputation. It integrates a shared spatial graph neural network to capture spatially invariant dependencies across domains, together with domain-specific temporal transformers that model distinct temporal patterns. Knowledge transfer is further enhanced by dual-level alignment: (i) spatial structural alignment that encourages similarity between the correlation matrices of spatial nodes across domains, and (ii) frequency-domain temporal alignment that transfers shared low-frequency trends to mitigate distribution discrepancy. Experiments on three water quality indicators from one hydrological monitoring network, under both point-wise and block-wise missingness, show that our method achieves the best accuracy in most settings, with the clearest gains under block-wise missingness. Code implementation is available https://github.com/kexin-kxzhang/CAPRI.
