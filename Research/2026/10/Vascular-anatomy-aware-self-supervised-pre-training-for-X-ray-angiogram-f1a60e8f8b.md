---
title: "Vascular anatomy-aware self-supervised pre-training for X-ray angiogram analysis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.11536"
tags: ["VasoMIM", "XA-170K", "自监督预训练"]
---

# Vascular anatomy-aware self-supervised pre-training for X-ray angiogram analysis

提出血管解剖感知的掩码图像建模框架VasoMIM，并构建17万张X光血管造影预训练集XA-170K，在六数据集四任务上取得SOTA。

[阅读原文](https://arxiv.org/abs/2602.11536)

## 内容

arXiv:2602.11536v2 Announce Type: replace
Abstract: Objective: X-ray angiography is the gold standard imaging modality for cardiovascular diseases. However, current deep learning approaches for X-ray angiogram analysis are severely constrained by the scarcity of annotated data. While large-scale self-supervised learning (SSL) has emerged as a promising solution, its potential in this domain remains largely unexplored, primarily due to the lack of effective SSL frameworks and large-scale datasets. Methods: To bridge this gap, we introduce a vascular anatomy-aware masked image modeling (VasoMIM) framework that explicitly integrates domain-specific anatomical knowledge. Specifically, VasoMIM comprises two key designs: an anatomy-guided masking strategy and an anatomical consistency loss. The former strategically masks vessel-containing patches to compel the model to learn robust vascular semantics, while the latter preserves structural consistency of vessels between the original and reconstructed images, enhancing the discriminability of the learned representations. In conjunction with VasoMIM, we curate XA-170K, the largest X-ray angiogram pre-training dataset to date. Results: We validate VasoMIM on four downstream tasks across six datasets, where it demonstrates superior transferability and achieves state-of-the-art performance compared to existing methods. Conclusion: Incorporating vascular anatomical knowledge into self-supervised pre-training enables more discriminative and transferable representations for X-ray angiogram analysis. Significance: These findings highlight the significant potential of VasoMIM as a foundation model for advancing a wide range of X-ray angiogram analysis tasks. VasoMIM and XA-170K are available on \href{https://github.com/Dxhuang-CASIA/XA-SSL}{GitHub} and \href{https://huggingface.co/datasets/waha2000huang/XA-170K}{Hugging Face}, respectively.
