---
title: "Zero-Shot Cross-Material Ptychographic Phase Reconstruction Using Deep Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.13969"
tags: ["叠层成像", "零样本迁移", "相位重建"]
---

# Zero-Shot Cross-Material Ptychographic Phase Reconstruction Using Deep Learning

提出局部到全局的深度学习框架直接重建叠层相位，跨材料零样本迁移，端到端耗时比迭代ePIE降低约10倍。

[阅读原文](https://arxiv.org/abs/2609.13969)

## 内容

arXiv:2609.13969v4 Announce Type: replace
Abstract: Ptychographic phase reconstruction is commonly formulated as an iterative inverse problem, requiring repeated object-probe updates and resulting in substantial computational cost for large-scale 4D-STEM data. We present a direct local-to-global learning framework that reconstructs full-field phase maps from diffraction measurements without iterative refinement during inference. The proposed network predicts local wrapped-phase patches from individual diffraction patterns using a sine-cosine representation, and the predictions are assembled into a full-field reconstruction using calibrated scan positions and Gaussian-weighted stitching. To evaluate generalization beyond the training domain, the model is trained on one material and directly applied to another in a zero-shot setting without target-domain fine-tuning. Experiments on AuPd and MoS$\_2$ demonstrate consistent cross-material transfer in both directions, with the proposed method achieving the best full-field MSE, PSNR, and MS-SSIM among the evaluated learning-based methods. Compared with the iterative ePIE approach, the proposed direct local-to-global pipeline reduces end-to-end reconstruction time by approximately 10$\times$, demonstrating its potential for efficient and transferable ptychographic reconstruction.
