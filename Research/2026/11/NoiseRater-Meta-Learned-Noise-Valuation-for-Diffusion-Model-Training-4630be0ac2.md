---
title: "NoiseRater: Meta-Learned Noise Valuation for Diffusion Model Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.08144"
tags: ["NoiseRater", "扩散训练", "噪声评估"]
---

# NoiseRater: Meta-Learned Noise Valuation for Diffusion Model Training

提出NoiseRater通过双层优化为扩散训练噪声实例打分，发现同时间步噪声价值不同且与时间步设计互补。

[阅读原文](https://arxiv.org/abs/2605.08144)

## 内容

arXiv:2605.08144v3 Announce Type: replace-cross
Abstract: Training a diffusion model involves two sources of randomness for each data sample: the timestep and the Gaussian noise realization. The timestep has been studied extensively through scheduling and weighting, whereas the impact of the noise realization at a given timestep is still underexplored. In this work, we examine whether different noise instances are equally informative. We introduce NoiseRater, a network that scores an individual noise instance conditioned on the data sample and timestep. The rater is learned through bilevel optimization, where its scores reweight the diffusion loss in the inner loop, and it is updated to reduce validation loss after the inner-loop updates. Using the trained rater to select training noise, we observe three properties of training noise. First, noise realizations at the same timestep are not equally useful: the rater's top-scored noise improves performance over i.i.d. sampling, while its bottom-scored noise degrades it. Second, this utility is contextual: it depends most strongly on the timestep, and to a lesser extent on the image and the class label. Third, noise selection is complementary to timestep-level design, retaining most of its gain when combined with existing scheduling and weighting schemes. These findings establish instance-level noise valuation as a new axis for understanding and improving diffusion training. Code is available at https://github.com/JoeZhao527/Noise-Rater.
