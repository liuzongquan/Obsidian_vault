---
title: "Adapting Foundation Models for Lesion-Aware Retrieval in 3D Neuroimaging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02201"
tags: ["病灶检索", "3D脑MRI", "基础模型适配"]
---

# Adapting Foundation Models for Lesion-Aware Retrieval in 3D Neuroimaging

提出病灶感知检索基准与适配框架，用注意力与多模态融合提升3D脑MRI病灶检索。

[阅读原文](https://arxiv.org/abs/2612.02201)

## 内容

arXiv:2612.02201v1 Announce Type: new
Abstract: Content-based image retrieval (CBIR) holds immense potential as a tool for clinical decision support and as a core component of modern medical AI workflows. However, retrieving localized lesions remains a significant challenge: generalist foundation models struggle to isolate subtle pathological signals from surrounding healthy tissue, and existing evaluation standards lack the capacity to assess lesion-specific retrieval for localized abnormalities. To bridge this gap, we first introduce a challenging lesion-aware retrieval benchmark of 3D brain MRIs alongside a suite of multi-criteria and fine-grained metrics designed to precisely quantify spatial and clinical similarity. We then propose an adaptation framework that includes a targeted attention mechanism to focus the retrieval process on pathologies, a multi-modal fusion scheme to integrate complementary clinical information across distinct MRI sequences, and a novel patch-based retrieval method. We extensively validate our approach across state-of-the-art 2D and 3D foundation models, providing a comprehensive comparative study of modern CBIR models and methods. Our code is available at https://github.com/Deemea/3D\_lesion\_retrieval.
