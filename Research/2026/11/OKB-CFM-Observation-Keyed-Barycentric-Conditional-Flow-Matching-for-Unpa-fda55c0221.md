---
title: "OKB-CFM: Observation-Keyed Barycentric Conditional Flow Matching for Unpaired Sparse-to-Dense Cardiac Shape Completion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28600"
tags: ["心脏形状补全", "条件流匹配", "稀疏标注"]
---

# OKB-CFM: Observation-Keyed Barycentric Conditional Flow Matching for Unpaired Sparse-to-Dense Cardiac Shape Completion

提出观测键控重心条件流匹配，跨未配对队列完成稀疏心脏分割，Dice 0.889。

[阅读原文](https://arxiv.org/abs/2611.28600)

## 内容

arXiv:2611.28600v1 Announce Type: new
Abstract: Completing cardiac segmentations from sparse cine magnetic resonance labels is challenging because acquired planes do not uniquely determine the underlying anatomy and patient-matched dense annotations are rarely available. We propose observation-keyed barycentric conditional flow matching for completion between clinically unpaired cohorts. Independently trained variational autoencoders represent sparse observations and dense shapes. A fixed memory associates simulated sparse keys with their source dense encodings, enabling candidate retrieval within the sparse latent space. A matching network aggregates the retrieved values into a query-dependent barycentric endpoint, toward which an endpoint-conditioned flow transports the sparse encoding. Individual candidate values provide alternative completion endpoints. On 327 real unpaired inputs, the method obtains encoder-feature Fr\'{e}chet and squared maximum mean discrepancy scores of 7.93 and 2.02 after scaling by 10,000 and 10,000,000, respectively, corresponding to reductions of 47.0\% and 94.2\% relative to contrastive unpaired translation. On a 34-file simulated test partition, evaluation against dense-VAE-reconstructed references yields a five-class mean Dice of 0.889, squared Chamfer distance of 6.15 square voxels, 95th-percentile surface distance of 3.88 voxels, and average symmetric surface distance of 1.50 voxels. These results characterize cohort-level feature agreement, observed-label consistency, and reconstruction under the stated reference construction. By complementing routine cine-based functional assessment with inferred multi-chamber anatomical context, this framework provides a basis for investigating how chamber morphology and spatial relationships relate to cardiac function.
