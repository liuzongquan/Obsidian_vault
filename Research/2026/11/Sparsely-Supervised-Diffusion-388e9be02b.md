---
title: "Sparsely Supervised Diffusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.02699"
tags: ["SSD", "扩散模型", "协方差抑制"]
---

# Sparsely Supervised Diffusion

提出稀疏监督扩散SSD，用掩码抑制数据协方差相关，98%像素被掩码仍保持有竞争力FID并缓解小数据不稳。

[阅读原文](https://arxiv.org/abs/2602.02699)

## 内容

arXiv:2602.02699v2 Announce Type: replace-cross
Abstract: Diffusion models have shown remarkable success across a wide range of generative tasks. However, they often suffer from spatially inconsistent generation, arguably due to excessive correlations learned by the model. This can produce samples that are locally plausible but globally inconsistent. We propose a principled method to mitigate this issue. Our method, sparsely supervised diffusion (SSD), is a simple yet effective masking framework that can be implemented with only a few lines of code. We analytically show that SSD fundamentally alters diffusion model training by modifying the spectrum of the data covariance and that it suppresses correlations in the data covariance matrix. Experiments show that our method more accurately approximates the underlying population score function, reduces memorization on small datasets, and promotes the use of essential contextual information during generation. Moreover, even when up to 98\% of pixels are masked, it achieves competitive FID scores across a range of datasets and, importantly, avoids the training instability commonly observed on small datasets.
