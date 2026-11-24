---
title: "Neutron Imaging Enhancement for Lithium Batteries Based on Swin-Transformer and Image Fusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29479"
tags: ["中子成像", "Swin-Transformer", "锂电池"]
---

# Neutron Imaging Enhancement for Lithium Batteries Based on Swin-Transformer and Image Fusion

结合改进Swin-Transformer与图像融合增强锂电池中子图像，PSNR达33.05 dB。

[阅读原文](https://arxiv.org/abs/2611.29479)

## 内容

arXiv:2611.29479v1 Announce Type: new
Abstract: Neutron imaging is highly sensitive to light elements such as lithium and is therefore valuable for non-destructive testing (NDT) and analyzing internal structural evolution in lithium batteries. However, limited neutron-source flux and detector performance often result in images with mixed noise, low contrast, and blurred edges, hindering accurate assessment of battery internal states. To address these issues, this paper proposes a lithium-battery neutron image enhancement method combining an improved Swin-Transformer with spatial-domain image fusion. First, an improved Swin-Transformer incorporating Multi-Dconv Head Transposed Attention (MDTA) and Global Response Normalization (GRN) extracts and reconstructs image features to suppress high-density white spots and Gaussian-Poisson mixed noise. Second, guided filtering and a gradient-adaptive mask are used for selective edge enhancement, while Contrast Limited Adaptive Histogram Equalization (CLAHE) improves local contrast. Finally, a spatial-frequency (SF)-based local block-weighted fusion mechanism adaptively combines the edge-enhanced and contrast-equalized images to preserve microscopic details while suppressing noise. Experiments show that, compared with BM3D, DnCNN, and GAN, the proposed method achieves strong performance in full-reference and no-reference evaluations. Its best PSNR and SSIM reach 33.0517 dB and 0.9637, respectively, while the NR-IQA and Natural Image Quality Evaluator (NIQE) scores are as low as 0.1794 and 4.0974. The method reduces artifacts and over smoothing, improving the visual fidelity and structural identifiability of lithium-battery neutron images.
