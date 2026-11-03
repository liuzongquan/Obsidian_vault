---
title: "NatureFusion: Rethinking Infrared and Visible Image Fusion as Natural Complementary Enhancement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01607"
tags: ["NatureFusion", "红外可见光融合", "流匹配"]
---

# NatureFusion: Rethinking Infrared and Visible Image Fusion as Natural Complementary Enhancement

论文将红外与可见光融合重新定义为自然互补增强，用生成基础模型监督与轻量适配器生成自然风格融合图像。

[阅读原文](https://arxiv.org/abs/2611.01607)

## 内容

arXiv:2611.01607v1 Announce Type: new
Abstract: In the absence of ground truth, most existing infrared and visible image fusion methods pursue fidelity to the source images and directly superimpose two physically distinct modalities. As a result, salient infrared targets appear as bright patches of thermal radiation pasted onto the scene. These patches obscure the original color and texture of the targets, so the fused images look unnatural to human observers and deviate from the data distribution learned by vision models pretrained on visible images. Therefore, we redefine infrared and visible image fusion as natural complementary enhancement rather than source fidelity, and propose NatureFusion, which exploits cross-modal complementary cues to infer a clear and natural visible-style image from low-quality visible and infrared image pairs. Specifically, to address the lack of ground truth, we employ a generative foundation model as the teacher to directly generate visually natural fused images for supervision. Furthermore, to fully distill the teacher's generative capability while reducing computational cost, we fine-tune a pretrained generative model with conditional flow matching through a light-weight fusion adapter. Last but not least, to further improve downstream performance without sacrificing natural appearance, we freeze the fusion adapter and introduce a detector-supervised task adapter that strengthens the complementary contribution of infrared. Extensive comparisons with seven multi-modal fusion and seven single-modality enhancement methods demonstrate that NatureFusion generates visually natural fused images with the best perceptual quality. Detection and segmentation models pretrained on visible images achieve substantially higher accuracy on our fused images than on those of any competing method.
