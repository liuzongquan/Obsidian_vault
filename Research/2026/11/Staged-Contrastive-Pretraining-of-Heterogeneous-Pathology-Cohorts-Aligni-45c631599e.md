---
title: "Staged Contrastive Pretraining of Heterogeneous Pathology Cohorts: Aligning H&E with IHC, Transcriptomics, and Proteomics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37768"
tags: ["HER2评分", "多模态预训练", "病理"]
---

# Staged Contrastive Pretraining of Heterogeneous Pathology Cohorts: Aligning H&E with IHC, Transcriptomics, and Proteomics

提出跨来源、缺失模态可知的分阶段多模态预训练，对齐H&E、IHC、转录组与蛋白组以改进HER2评分。

[阅读原文](https://arxiv.org/abs/2611.37768)

## 内容

arXiv:2611.37768v1 Announce Type: cross
Abstract: Accurate HER2 assessment guides breast cancer therapy, yet most deep learning approaches rely on a single stain or modality and a single cohort. The motivation of the study is driven by the need to understand the implications of both transcriptomics and proteomics data in informing multimodal contrastive learning of heterogeneous pathology. In addition, we seek to know if staged pairing of multimodal data can improve HER2 scoring since HER2-low matters clinically and H&E-only scoring is hard. We aim to leverage this multimodal contrastive learning to improve tumor classification, HER2 scoring, and typing of expressed protein. We present a multimodal self-supervised pretraining framework that learns a shared representation from paired H&E and IHC images, transcriptomics, and proteomics. Because no public dataset provides all four modalities for the same patients, we pretrain on three complementary sources: ACROBAT (H&E-IHC), TCGA-BRCA (H&E-RNA), and CPTAC-BRCA (H&E-protein), in a staged learning approach through warm starts with incremental modality pairing. A presence-masked loss handles modalities that are missing from each sample, so partially paired data can be used without imputation. Our contribution is the combination of cross-source, missing-modality-aware multimodal pretraining with pathology-specific downstream tasks, not a new contrastive objective.
