---
title: "DiE-VL: Robust and Transferable Defense against Image Editing via VLM Perturbation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38794"
tags: ["DiE-VL", "图像保护", "VLM扰动"]
---

# DiE-VL: Robust and Transferable Defense against Image Editing via VLM Perturbation

仅用预训练VLM优化单张保护扰动即可跨编辑模型复用，指令遵循率至少降71.6%且经压缩缩放仍有效。

[阅读原文](https://arxiv.org/abs/2611.38794)

## 内容

arXiv:2611.38794v1 Announce Type: new
Abstract: Image editing methods based on vision-language models (VLMs) combine reference images and user instructions to guide generation, making image modification more accessible while exposing public images to unauthorized manipulation. Existing defenses primarily target image encoding and denoising in diffusion models, whereas VLM-oriented protection fails to reliably suppress edits when a single protected image is transferred across editing models or subjected to compression and resizing. We introduce DiE-VL, which optimizes image perturbations using only a pretrained VLM, without accessing downstream generative model parameters, so that one protected image per original can be directly reused across editing models. Using the original-image representations as references, DiE-VL jointly disrupts the VLM's encoding of images and editing instructions, strengthens this disruption through intermediate-layer supervision, and adaptively selects system prompt and user editing instruction pairs for optimization based on final-layer instruction representation similarity. To maintain effectiveness across model pipelines and image sharing, we jointly optimize a single perturbation over diverse visual preprocessing grids, JPEG compression, and resizing. In experiments with 100 images and 200 tasks with unseen instructions, the same set of protected images is directly used on Step1X-Edit and Qwen-Image-Edit, reducing instruction adherence by at least 71.6% relative to the strongest baseline on each model and yielding smaller perceptual differences between the protected and original images than all four baselines. After JPEG compression or resizing, the same protected images still yield the lowest instruction adherence across all tested conditions.
