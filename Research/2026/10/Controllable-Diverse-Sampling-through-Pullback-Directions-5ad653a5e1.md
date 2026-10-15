---
title: "Controllable Diverse Sampling through Pullback Directions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14294"
tags: ["扩散模型", "多样性采样", "Pullback"]
---

# Controllable Diverse Sampling through Pullback Directions

论文提出免训练方法，利用条件嵌入到图像空间映射的pullback几何寻找最敏感方向以提升生成多样性。

[阅读原文](https://arxiv.org/abs/2610.14294)

## 内容

arXiv:2610.14294v1 Announce Type: new
Abstract: Conditional diffusion models can generate high-quality images that align closely with a given prompt. However, samples generated from different random seeds may remain visually similar, limiting creative exploration. Existing approaches can increase variation, but often require additional optimization or sampling overhead, while stronger perturbations may introduce distortions that degrade image quality or prompt alignment. We propose a training-free method that leverages the local pullback geometry induced by the mapping from the conditioning-embedding space to the image space to identify directions of maximal output sensitivity. By steering different sampling trajectories along these directions, we encourage distinct generations while maintaining consistency with the conditioning signal. Experiments on MS-COCO and BrushNet show the efficacy of the method in improving diversity on prompt-conditioned image generation and inpainting.
