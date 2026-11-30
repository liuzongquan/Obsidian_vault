---
title: "DNA-Prior: Unsupervised Denoise Anything via Dual-Domain Prior"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.23124"
tags: ["DNA-Prior", "无监督去噪", "医学图像"]
---

# DNA-Prior: Unsupervised Denoise Anything via Dual-Domain Prior

提出免训练无监督去噪框架DNA-Prior，结合隐式神经与频谱-空间先验，并给出频率解耦的重建动力学分析。

[阅读原文](https://arxiv.org/abs/2511.23124)

## 内容

arXiv:2511.23124v2 Announce Type: replace
Abstract: Medical image denoising is commonly addressed using supervised models trained on large paired datasets, limiting their applicability across heterogeneous imaging modalities and data-scarce clinical settings. To address this limitation, we introduce DNA-Prior, a training-free unsupervised denoising framework that reconstructs clean images directly from corrupted observations by coupling implicit neural and explicit spectral-spatial priors. Specifically, an untrained neural parameterisation provides an implicit architectural prior, while a frequency-domain fidelity term and spatial regularisation jointly constrain the reconstruction, requiring neither external training data nor modality-specific training. Beyond the formulation, we provide a theoretical characterisation of DNA-Prior as a pullback optimisation of the spectral-spatial energy through the neural parameterisation. Under a neural tangent kernel approximation and local linearisation of the regulariser, we derive frequency-decoupled reconstruction dynamics that characterise how neural spectral bias and explicit regularisation jointly govern noise suppression and structural preservation, and establish finite optimal stopping behaviour. Experiments demonstrate consistent improvements over classical, implicit-prior, and hybrid unsupervised denoising baselines while preserving fine anatomical structures. More importantly, DNA-Prior extends beyond denoising, providing task-agnostic structural guidance to pretrained foundation models without retraining. When integrated with Medical-SAM3, it improves downstream segmentation under both box and text prompting, achieving up to an 18.13-percentage-point improvement in Dice score under severe noise and highlighting the potential of structural priors to enhance foundation-model robustness.
