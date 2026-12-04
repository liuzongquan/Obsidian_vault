---
title: "ArticuLatent: Grounding Articulation in Generative Latent Space"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04937"
tags: ["ArticuLatent", "关节物体", "3D生成先验"]
---

# ArticuLatent: Grounding Articulation in Generative Latent Space

ArticuLatent复用预训练3D生成器特征解码铰接结构，仅用1.8万监督资产即在合成基准超越既往方法。

[阅读原文](https://arxiv.org/abs/2612.04937)

## 内容

arXiv:2612.04937v1 Announce Type: new
Abstract: Creating articulated 3D assets requires precise part geometry modeling and joint estimation, which remain challenging under scarce articulation supervision. Recent advances in static 3D generation offer a promising solution, allowing us to decouple geometry modeling from articulation reasoning. In this work, we repurpose a pretrained 3D generator as a geometric feature backbone for articulation grounding. Its spatially structured latents and intermediate flow features preserve fine-grained surface detail while capturing object-wide context, providing geometric knowledge on which articulation supervision can build. We introduce ArticuLatent, a model that decodes these features through a kinematics-guided architecture. Given a single point click per moving part and a kinematic graph supplied by a VLM agent, three lightweight decoders perform part segmentation, label upsampling, and relation-conditioned joint estimation. Trained on just 18K articulation-supervised assets (approximately 12% of the training assets used by prior work), ArticuLatent achieves superior performance on synthetic benchmarks, transfers to noisy real-world scans, and supports single-image articulated asset creation when paired with an image-to-3D generator.
