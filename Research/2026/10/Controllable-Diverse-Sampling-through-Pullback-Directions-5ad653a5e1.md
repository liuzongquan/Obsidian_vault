---
title: "Controllable Diverse Sampling through Pullback Directions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14294"
tags: ["扩散模型", "采样多样性", "Pullback方向"]
---

# Controllable Diverse Sampling through Pullback Directions

论文提出免训练方法，利用条件嵌入到图像空间的pullback几何定位最敏感方向，提升条件图像生成与修复的多样性。

[阅读原文](https://arxiv.org/abs/2610.14294)

## 内容

arXiv:2610.14294v1 Announce Type: new
Abstract: Conditional diffusion models can generate high-quality images that align closely with a given prompt. However, samples generated from different random seeds may remain visually similar, limiting creative exploration. Existing approaches can increase variation, but often require additional optimization or sampling overhead, while stronger perturbations may introduce distortions that degrade image quality or prompt alignment. We propose a training-free method that leverages the local pullback geometry induced by the mapping from the conditioning-embedding space to the image space to identify directions of maximal output sensitivity. By steering different sampling trajectories along these directions, we encourage distinct generations while maintaining consistency with the conditioning signal. Experiments on MS-COCO and BrushNet show the efficacy of the method in improving diversity on prompt-conditioned image generation and inpainting.
