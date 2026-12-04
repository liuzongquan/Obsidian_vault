---
title: "CLIFO: A clinically guided foundation model for multi-level analysis of retinal optical coherence tomography"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05558"
tags: ["CLIFO", "OCT", "医学基础模型"]
---

# CLIFO: A clinically guided foundation model for multi-level analysis of retinal optical coherence tomography

提出临床引导OCT基础模型CLIFO，用35万体积与7.8万报告两阶段预训练，跨28数据集领先。

[阅读原文](https://arxiv.org/abs/2612.05558)

## 内容

arXiv:2612.05558v1 Announce Type: new
Abstract: Optical coherence tomography (OCT) is fundamental for diagnosing retinal diseases. Manual analysis requires inspecting each B-scan of the OCT volume and integrating the findings. This process is highly laborious, limiting the full exploitation of OCT data in daily practice. While OCT foundation models (FMs) have shown great potential, they are limited either by their reliance on generic self-supervised learning (SSL), or their inability to process volumetric data. Here, we present CLIFO, a clinically guided FM for OCT. CLIFO is pretrained on a dataset with 350,000 volumes and 78,000 curated clinical reports using a two-stage process reflecting the hierarchical nature of OCT data and the clinical workflow. First, a B-scan encoder is trained by combining SSL and pseudo-label supervision. Then, a volume feature encoder learns to integrate B-scan features by predicting clinical reports. We evaluated CLIFO's representations at all levels of the OCT data hierarchy (local, B-scan, and volume) using clinically relevant tasks from 28 public datasets, including diagnosis, retrieval, change detection, and segmentation. CLIFO outperforms existing FMs for OCT and generic SSL methods across all task types, especially for volume-level diagnosis in cross-dataset scenarios and low-data regimes.
