---
title: "MGE: A Membership Guided Data Extraction Attack against Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10678"
tags: ["MGE", "扩散模型", "数据提取攻击"]
---

# MGE: A Membership Guided Data Extraction Attack against Diffusion Models

提出成员引导提取框架MGE，可从预训练扩散模型提取数百张训练图像，揭示隐私风险。

[阅读原文](https://arxiv.org/abs/2611.10678)

## 内容

arXiv:2611.10678v1 Announce Type: new
Abstract: Recently, diffusion models have achieved remarkable performance in image generation. However, their inherent memory properties introduce a potential safety risk of training data leakage, i.e., data extraction attack. To illustrate such risk, we propose a membership guided extraction (MGE) framework to effectively extract training data from a pre-trained diffusion model. Our core idea is to formulate the data extraction as a conditional generation, where the condition signal is from a membership inference classifier. To improve the success rate and efficiency of MGE, we propose adversarial gradient and parallel branch decoding. Our experiments on image generation benchmarks demonstrate that our MGE can extract hundreds of images, which shows that more attention should be paid to privacy-preserving of diffusion model.
