---
title: "Less Supervision, Better Generalization: Weakly Supervised Fake Region Localization in Diffusion-Edited Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.36882"
tags: ["ReGFLoW", "伪造区域定位", "弱监督"]
---

# Less Supervision, Better Generalization: Weakly Supervised Fake Region Localization in Diffusion-Edited Images

提出ReGFLoW弱监督框架，用扩散重建误差定位扩散编辑图像的伪造区域。

[阅读原文](https://arxiv.org/abs/2609.36882)

## 内容

arXiv:2609.36882v3 Announce Type: replace
Abstract: Localizing AI-edited regions is essential for interpretable forensic analysis, but remains challenging due to subtle and spatially distributed artifacts that are misaligned with semantic or object boundaries. Existing approaches rely on pixel-level supervision from controlled editing pipelines, which is difficult to scale and can introduce misleading signals: artifacts frequently extend beyond annotated regions, while out-of-mask pixels are treated as authentic. This limits models' ability to capture transferable evidence and generalize across generators and datasets. To address these issues, we propose ReGFLoW, a Reconstruction-Guided Fake Localization framework under Weak supervision, which is the first weakly supervised approach for diffusion-edited fake region localization. ReGFLoW requires only real/fake labels at the image-level and uses diffusion reconstruction errors as dense spatial guidance to inject them into both feature and score spaces. Furthermore, by artifact-centric multiple instance learning, ReGFLoW utilizes localized diffusion evidence without relying on semantic-affinity or boundary-based pseudo-mask priors. Extensive experiments show competitive cross-generator localization, while ReGFLoW outperforms all evaluated fully supervised baselines when evaluation includes both partially edited and fully synthetic images and in cross-dataset tests, without target-domain adaptation.
