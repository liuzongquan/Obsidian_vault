---
title: "Fairness Evaluation for Diffusion and Flow Models Should Account for the Generation Path: Implications for Clinical Imaging"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28077"
tags: ["采样路径", "公平性评估", "医学影像"]
---

# Fairness Evaluation for Diffusion and Flow Models Should Account for the Generation Path: Implications for Clinical Imaging

论证扩散与流模型的公平性评估应纳入采样过程，给出不同采样器下群体误差可不同的数学例子并以年龄条件MRI合成实验佐证。

[阅读原文](https://arxiv.org/abs/2611.28077)

## 内容

arXiv:2611.28077v2 Announce Type: replace-cross
Abstract: Medical image generation models are often evaluated using images produced by a single sampling procedure. Diffusion and flow models can vary the number and timing of sampling steps or change numerical solvers without changing their trained parameters. These choices can alter generated images and the clinical measurements derived from them. We argue that fairness results obtained under one sampling procedure should not be assumed to hold under another, particularly when changes in sampling affect clinical task errors differently across patient groups. The sampling procedure is therefore part of the generative system being evaluated. We define subgroup differences in clinical task error across sampling procedures and provide a mathematical example showing that two groups can have identical outputs under the exact dynamics and a reference sampler but different errors under an alternative sampler. We also extend this result to stochastic generation under shared noise. An age-conditioned MRI synthesis experiment illustrates how changing the number and timing of sampling steps alters two image-derived measurements. We therefore argue that fairness evaluation should assess the sampling procedure used in practice and examine intermediate generation states when they help explain clinically relevant errors across patient groups. Analysis code is available at https://github.com/rdharini2001/generation-path-fairness
