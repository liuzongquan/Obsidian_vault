---
title: "Unified Text-Image Generation with Weakness-Targeted Post-Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.04339"
tags: ["BAGEL", "文本图像生成", "后训练"]
---

# Unified Text-Image Generation with Weakness-Targeted Post-Training

在BAGEL上研究弱点定向奖励后训练，实现学习式模态切换并提升文本渲染。

[阅读原文](https://arxiv.org/abs/2601.04339)

## 内容

arXiv:2601.04339v4 Announce Type: replace-cross
Abstract: Unified multimodal generation architectures that jointly produce text and images have recently emerged as a promising direction for text-to-image (T2I) synthesis. In one approach, the model first generates a textual reasoning trace, and a manual modality switch in the inference pipeline then starts image generation. We study reward-weighted post-training with fully self-generated synthetic data for this reasoning-conditioned generation mode on BAGEL, a 14B mixture-of-transformers model that pairs autoregressive text generation with flow-matching image synthesis. Our post-training enables a learned modality switch, so the model itself can trigger image generation after its reasoning. We train on prompts that target the model's generation weaknesses, which yield better results than general image-caption or benchmark-derived prompts, a gain we do not attribute to weakness targeting alone. Our approach improves multimodal image generation on object-centric prompt alignment and text rendering, while remaining comparable on dense-prompt alignment and knowledge-intensive generation. We examine the impact of joint text-image generation on T2I performance and the relative importance of each modality during post-training. We apply the reward weight to the text loss, the image loss, or both, and compare against image-only post-training on the same images and reward labels. These modality ablations show that weighting both losses is most effective, and that reward weighting outperforms supervised fine-tuning in both multimodal and image-only post-training, especially for text rendering. A comparison of the two generation modes shows that reasoning helps on knowledge-intensive prompts, while image-only generation remains stronger on dense-prompt alignment and text rendering.
