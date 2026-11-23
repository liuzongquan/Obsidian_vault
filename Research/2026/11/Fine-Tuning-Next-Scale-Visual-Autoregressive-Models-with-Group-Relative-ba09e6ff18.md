---
title: "Fine-Tuning Next-Scale Visual Autoregressive Models with Group Relative Policy Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.23331"
tags: ["GRPO", "视觉自回归", "奖励微调"]
---

# Fine-Tuning Next-Scale Visual Autoregressive Models with Group Relative Policy Optimization

将GRPO用于下一尺度视觉自回归模型微调，利用美学与CLIP奖励提升图像质量并扩展到预训练外风格。

[阅读原文](https://arxiv.org/abs/2505.23331)

## 内容

arXiv:2505.23331v3 Announce Type: replace-cross
Abstract: Fine-tuning pre-trained generative models with Reinforcement Learning (RL) has emerged as an effective approach for aligning outputs more closely with nuanced human preferences. In this paper, we investigate the application of Group Relative Policy Optimization (GRPO) to fine-tune next-scale visual autoregressive (VAR) models. Our empirical results demonstrate that this approach enables alignment to intricate reward signals derived from aesthetic predictors and CLIP embeddings, significantly enhancing image quality and enabling precise control over the generation style. Interestingly, by leveraging CLIP, our method can help VAR models generalize beyond their initial ImageNet distribution: through RL-driven exploration, these models can generate images aligned with prompts referencing image styles that were absent during pre-training. In summary, we show that RL-based fine-tuning is both efficient and effective for VAR models, benefiting particularly from their fast inference speeds, which are advantageous for online sampling, an aspect that poses significant challenges for diffusion-based alternatives.
