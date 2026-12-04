---
title: "Counterfactual First-Success Injection for Text-to-Image Diffusion RL"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05897"
tags: ["CoFI", "扩散RL", "反事实首成功"]
---

# Counterfactual First-Success Injection for Text-to-Image Diffusion RL

提出反事实首成功注入CoFI，在无满足项时用反事实负提示生成并注入成功样本，提升提示对齐。

[阅读原文](https://arxiv.org/abs/2612.05897)

## 内容

arXiv:2612.05897v1 Announce Type: new
Abstract: Group-relative reinforcement learning (RL) has been widely used to post-train text-to-image models. These methods sample multiple images for one prompt and learn from differences in their rewards. For text-image alignment, the reward often comes from a vision-language model (VLM) judge that checks each requirement of the prompt. However, when no image satisfies a requirement, that requirement provides no learning signal, and the model rarely produces a first satisfying image on its own. We observe that the model itself can satisfy many such requirements when it samples with guidance whose negative prompt is a counterfactual partner that differs from the prompt only in the failed requirement. We therefore propose Counterfactual First-Success Injection (CoFI). When no image satisfies a requirement, CoFI generates additional images using the partner as the negative prompt and injects only those that satisfy the requirement into the group. CoFI trains on these images with DiffusionNFT, replaying them when the same failure recurs and giving full credit to images that satisfy every requirement. From the prompt alone and without guidance, the trained model satisfies held-out requirements of this kind on 43.9% of images, compared with 39.8% for DiffusionNFT. Its images also satisfy more of the prompt's requirements, with similar image quality. It outscores DiffusionNFT on GenEval, DPG-Bench and Arena-T2I Hard, whose prompts it never trained on.
