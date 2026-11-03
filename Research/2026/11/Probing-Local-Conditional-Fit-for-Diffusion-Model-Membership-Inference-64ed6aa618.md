---
title: "Probing Local Conditional Fit for Diffusion Model Membership Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02578"
tags: ["LoFIT", "成员推断", "扩散模型"]
---

# Probing Local Conditional Fit for Diffusion Model Membership Inference

提出LoFIT，利用条件预测偏移的一阶响应做扩散模型成员推断，仅需前向查询并在四个数据集上提升区分度。

[阅读原文](https://arxiv.org/abs/2611.02578)

## 内容

arXiv:2611.02578v1 Announce Type: new
Abstract: Membership inference determines whether a candidate example was used to train a text-to-image diffusion model and is an important tool for auditing training-data use. We identify a directional membership signal in \emph{conditional prediction shifts}, the changes in predicted noise under alternative text conditions at a fixed noisy input: whether movement toward the alternative prediction initially lowers or raises the denoising loss from its value under the original caption. Members exhibit less room for such local improvement. To quantify this response, we propose \emph{LoFIT} (Local Conditional Fit), which measures the initial response of the denoising loss along normalized prediction shifts and aggregates it across multiple text conditions and diffusion states. LoFIT requires no target-model gradients and can be computed using only forward queries to the denoiser. Evaluations on four datasets show improved membership discrimination across fine-tuned and pretrained models. LoFIT distinguishes members early in fine-tuning, while the naive denoising-loss baseline remains near chance. Controlled comparisons show that the membership signal is concentrated in the first-order response, with little discrimination from prediction-shift magnitude alone.
