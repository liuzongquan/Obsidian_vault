---
title: "Synthetic Leprosy Image Generation Using Mask-Conditioned Latent Diffusion and Transfer Learning from Large Chronic Wound Datasets"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.13226"
tags: ["麻风病灶", "潜在扩散", "迁移学习"]
---

# Synthetic Leprosy Image Generation Using Mask-Conditioned Latent Diffusion and Transfer Learning from Large Chronic Wound Datasets

用慢性伤口数据训练掩码条件扩散模型并微调至麻风病灶图像生成。

[阅读原文](https://arxiv.org/abs/2609.13226)

## 内容

arXiv:2609.13226v2 Announce Type: replace
Abstract: Machine learning for neglected tropical diseases is limited by data, not algorithms: public annotated image sets for leprosy (Hansen's disease) number in the hundreds. We ask whether a model trained on abundant chronic wound photography transfers to this low-data regime. We build a three-stage pipeline: a DeepLabV3-ResNet50 segmenter supplies lesion masks for two wound datasets that ship without them; a mask-conditioned latent diffusion model built from Stable Diffusion 1.5 components is trained on 3,280 wound crops; and the model is fine-tuned on leprosy image-mask pairs from CO2Wounds-V2 (764 images of 96 patients). We evaluate on 136 held-out leprosy lesions using LPIPS anchored by a real-versus-real baseline, kernel inception distance (KID), and a paired design that runs both models on the same input. Fine-tuning moved the generated distribution toward real held-out leprosy images: KID fell from 0.167 to 0.089, and LPIPS distance to real images from 0.806 to 0.765, with non-overlapping 95% confidence intervals. Giving the base model the leprosy prompt alone did not reproduce the gain (KID 0.250). For a fixed input, fine-tuning changes the output less than a new random seed does (paired LPIPS 0.544 versus 0.728): it keeps layout and alters tissue color and texture. The generated set shows no mode collapse (internal diversity 0.734 versus 0.667 for real images). A dataset audit shows that a majority of training images carry synthetic flat regions from preprocessing, which the fine-tuned model partly reproduces. Chronic wound photography is a viable donor domain for leprosy lesion synthesis; the remaining barrier is semantic control rather than image quality.
