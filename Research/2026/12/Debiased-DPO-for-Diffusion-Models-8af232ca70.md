---
title: "Debiased DPO for Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.06195"
tags: ["DeDPO", "扩散模型对齐", "双重稳健估计"]
---

# Debiased DPO for Diffusion Models

提出DeDPO将因果推断中的双重稳健估计引入DPO以纠正合成偏好标签偏差，在同等人工标注预算下优于标准DPO，用四分之一人工标注接近全监督表现。

[阅读原文](https://arxiv.org/abs/2602.06195)

## 内容

arXiv:2602.06195v2 Announce Type: replace
Abstract: Direct Preference Optimization (DPO) enables offline alignment of diffusion models from preference pairs without explicit reward modeling, but scaling DPO requires large amounts of expensive human preference data. In this paper, we consider a semi-supervised setting in which only a small subset of preference pairs is annotated by humans, while the remaining, much larger pool is labeled with inexpensive synthetic feedback, e.g., vision-language models scoring image pairs or self-training from the current model. However, such synthetic supervision is not a substitute for human judgment: it can be systematically misaligned, so naively mixing human and synthetic preferences can lead to misaligned model behavior. We introduce DeDPO, a debiased objective that integrates a doubly robust estimator from causal inference into DPO to correct synthetic-label misalignment while preserving the simplicity of DPO. Experiments show improved label efficiency and robustness to synthetic-labeler quality, allowing DeDPO to outperform standard DPO under the same human-label budget and to approach fully human-supervised performance despite using four times fewer human-labeled examples.
