---
title: "NeuroRefine: Attribute-guided Reconstruction Of Viewed Images From fMRI"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33309"
tags: ["NeuroRefine", "fMRI重建", "扩散精修"]
---

# NeuroRefine: Attribute-guided Reconstruction Of Viewed Images From fMRI

提出NeuroRefine以fMRI低级图像为条件精修重建，图像更锐利且语义相似度持平。

[阅读原文](https://arxiv.org/abs/2611.33309)

## 内容

arXiv:2611.33309v2 Announce Type: replace-cross
Abstract: Diffusion models have advanced fMRI-based image reconstruction, yet the strongest existing pipeline still loses information at its generative stage. Its low-level branch captures the outline of the figure, but the subsequent diffusion model often mispaints color, object identity and layout. We instead condition the refiner directly on the fMRI-derived low-level image, and we use a prompt retrieved from predicted CLIP embeddings to supply only the content that the low-level image lacks. A frozen image-editing model carries out the refinement. On shared NSD concepts, scored with the baseline's own metric code, the method produces markedly sharper images and is preferred by a learned human-preference model, while its semantic similarity matches the baseline. It trades some low-level spatial agreement for texture and semantic fidelity, and the low-level image acts as an explicit spatial prior rather than a lossless layout. The standard metric panel mixes low-level and semantic factors that partly disagree, and some of its measures are saturated or reward blurring, so we report these factors separately and quantify where they conflict. We further show that the content signal originates in visual cortex, with attribution concentrated in visual and dorsal attention networks, and that ablating the most salient cortical vertices degrades prediction more than ablating random ones. We also depicted the CLIP readout's weight distribution in visual cortex. Additionally, we analyzed significant failure causes, which points direction for future work.
