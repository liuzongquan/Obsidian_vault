---
title: "ULTRA: A Unified Lifted Transformer for 3D CT Vision-Language Pretraining with 2D X-rays"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00288"
tags: ["ULTRA", "CT预训练", "X光协同"]
---

# ULTRA: A Unified Lifted Transformer for 3D CT Vision-Language Pretraining with 2D X-rays

提出ULTRA用单一Transformer编码2D X光与3D CT并共享权重，文本到图像R@5较此前最好结果提升10.9点。

[阅读原文](https://arxiv.org/abs/2612.00288)

## 内容

arXiv:2612.00288v1 Announce Type: new
Abstract: Medical vision-language models are limited by data, particularly for 3D CT: approximately 100K public CT-report pairs exist, compared with over 10 times as many for chest X-rays. Since chest CT and X-ray reports largely describe the same findings, we aim to train on both modalities with as many shared parameters as possible. We introduce the Unified Lifted Transformer (ULTRA), which uses a single transformer to encode both 2D X-ray images and 3D CT volumes. ULTRA builds on PlaneCycle, a training-free lifting operator that cycles 2D attention over the three orthogonal planes. Using this operator, ULTRA encodes the full CT volume at high resolution at the computational cost of 2D attention. It is initialized from DINOv3 and shares weights across modalities, allowing X-ray reports to supervise CT representations without paired CT and X-ray images. The design is simple: one encoder trained in a single stage, without additional fusion modules or CT self-supervised pretraining. Trained on CT-RATE alone, ULTRA already surpasses prior models, and it scales with data: with more CT data and X-ray co-training, it exceeds the prior state of the art in text-to-image R@5 by 10.9 points. On 4 multinational external test sets, our models consistently lead in zero-shot retrieval and classification. ULTRA also transfers to CT report generation, outperforming most existing methods even with its image encoder frozen. These results support ULTRA as a simple, unified and scalable framework for CT vision-language pretraining. Code and model weights will be released.
