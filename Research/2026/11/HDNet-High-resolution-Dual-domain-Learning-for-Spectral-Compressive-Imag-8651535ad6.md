---
title: "HDNet: High-resolution Dual-domain Learning for Spectral Compressive Imaging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2203.02149"
tags: ["HDNet", "高光谱重建", "双域学习"]
---

# HDNet: High-resolution Dual-domain Learning for Spectral Compressive Imaging

提出HDNet高分辨率双域学习网络，融合空间-光谱注意力与频域学习提升高光谱重建质量。

[阅读原文](https://arxiv.org/abs/2203.02149)

## 内容

arXiv:2203.02149v3 Announce Type: replace-cross
Abstract: The rapid development of deep learning provides a better solution for the end-to-end reconstruction of hyperspectral image (HSI). However, existing learning-based methods have two major defects. Firstly, networks with self-attention usually sacrifice internal resolution to balance model performance against complexity, losing fine-grained high-resolution (HR) features. Secondly, even if the optimization focusing on spatial-spectral domain learning (SDL) converges to the ideal solution, there is still a significant visual difference between the reconstructed HSI and the truth. Therefore, we propose a high-resolution dual-domain learning network (HDNet) for HSI reconstruction. On the one hand, the proposed HR spatial-spectral attention module with its efficient feature fusion provides continuous and fine pixel-level features. On the other hand, frequency domain learning (FDL) is introduced for HSI reconstruction to narrow the frequency domain discrepancy. Dynamic FDL supervision forces the model to reconstruct fine-grained frequencies and compensate for excessive smoothing and distortion caused by pixel-level losses. The HR pixel-level attention and frequency-level refinement in our HDNet mutually promote HSI perceptual quality. Extensive quantitative and qualitative evaluation experiments show that our method achieves SOTA performance on simulated and real HSI datasets. Code and models will be released at https://github.com/caiyuanhao1998/MST . An online Gradio demo is available on HuggingFace at https://huggingface.co/spaces/CaiYuanhao/MST
