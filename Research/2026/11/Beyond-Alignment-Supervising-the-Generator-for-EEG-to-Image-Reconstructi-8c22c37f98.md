---
title: "Beyond Alignment: Supervising the Generator for EEG-to-Image Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19232"
tags: ["EEG-to-image", "GDS", "脑解码"]
---

# Beyond Alignment: Supervising the Generator for EEG-to-Image Reconstruction

提出生成派生监督GDS，以图像条件教师指导EEG条件扩散生成器，提升脑电解码图像重建保真度。

[阅读原文](https://arxiv.org/abs/2611.19232)

## 内容

arXiv:2611.19232v1 Announce Type: new
Abstract: Visual brain decoding translates neural activity into human-interpretable images. While recent EEG-to-image reconstruction methods rely on aligning EEG signals with pretrained visual embeddings to condition an image generator, we empirically demonstrate that stronger cross-modal alignment do not translate into comparable gains in reconstruction quality. This indicates that improving the input condition alone is insufficient; the generative process itself requires explicit supervision. Although Representation Alignment (REPA) offers a solution by guiding diffusion transformers with pretrained vision encoder features, we find that EEG-conditioned generators struggle to follow these fixed targets. To address this mismatch, we introduce generation-derived supervision (GDS): an image-conditioned teacher that translates static image-encoder features into the internal representation space of a diffusion transformer. Our EEG-conditioned student generator closely tracks these dynamic targets during denoising, discarding the teacher at inference. Evaluated on THINGS-EEG and THINGS-MEG, our approach consistently outperforms conditioning-centric baselines, achieving state-of-the-art reconstruction fidelity.
