---
title: "Beyond Alignment: Supervising the Generator for EEG-to-Image Reconstruction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19232"
tags: ["EEG到图像", "生成监督", "扩散Transformer"]
---

# Beyond Alignment: Supervising the Generator for EEG-to-Image Reconstruction

指出更强跨模态对齐未必提升重建质量，提出生成派生监督GDS，在THINGS-EEG与THINGS-MEG上达SOTA。

[阅读原文](https://arxiv.org/abs/2611.19232)

## 内容

arXiv:2611.19232v2 Announce Type: replace-cross
Abstract: Visual brain decoding translates neural activity into human-interpretable images. While recent EEG-to-image reconstruction methods rely on aligning EEG signals with pretrained visual embeddings to condition an image generator, we empirically demonstrate that stronger cross-modal alignment do not translate into comparable gains in reconstruction quality. This indicates that improving the input condition alone is insufficient; the generative process itself requires explicit supervision. Although Representation Alignment (REPA) offers a solution by guiding diffusion transformers with pretrained vision encoder features, we find that EEG-conditioned generators struggle to follow these fixed targets. To address this mismatch, we introduce generation-derived supervision (GDS): an image-conditioned teacher that translates static image-encoder features into the internal representation space of a diffusion transformer. Our EEG-conditioned student generator closely tracks these dynamic targets during denoising, discarding the teacher at inference. Evaluated on THINGS-EEG and THINGS-MEG, our approach consistently outperforms conditioning-centric baselines, achieving state-of-the-art reconstruction fidelity.
