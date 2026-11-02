---
title: "TAPE: Learning General Audio Effect Representations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40759"
tags: ["音频效果估计", "可微DSP", "TAPE"]
---

# TAPE: Learning General Audio Effect Representations

提出TAPE从参考音频估计八类效果器参数并迁移到新素材，频谱误差低于DeepAFx-ST且比逐例搜索快275倍。

[阅读原文](https://arxiv.org/abs/2610.40759)

## 内容

arXiv:2610.40759v1 Announce Type: cross
Abstract: Musicians and mixing engineers often can decipher the signal processing chain they hear on a reference recording, then adapt it to new material. We present TAPE (Transformations of Audio Parameter Embeddings), which estimates this processing from the processed reference audio alone. An encoder trained to identify processors in eight major effect families maps the reference to an embedding. A differentiable digital signal processing (DSP) chain decodes the embedding into editable parameters in one forward pass and applies them to a different unprocessed recording. Its modules are equalization, compression, waveshaping, a small residual network, and reverberation. TAPE achieves lower spectral error than DeepAFx-ST, the previous state of the art for single-step regression, and lower spectral error than per-example search over a chain approximating ST-ITO's, while running 275$\times$ faster than that search. Because the decoder outputs DSP parameters, its chain can also run causally: a C++ implementation with the trained weights processed 128-sample buffers 1.8$\times$ faster than real time, with no missed deadlines.
