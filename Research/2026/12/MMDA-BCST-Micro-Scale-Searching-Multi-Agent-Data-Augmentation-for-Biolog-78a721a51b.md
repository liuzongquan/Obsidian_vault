---
title: "MMDA-BCST: Micro-Scale Searching Multi-Agent Data Augmentation for Biologically Consistent Spatial Transcriptomics Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39556"
tags: ["MMDA-BCST", "多智能体", "空间转录组"]
---

# MMDA-BCST: Micro-Scale Searching Multi-Agent Data Augmentation for Biologically Consistent Spatial Transcriptomics Prediction

提出MMDA-BCST多智能体数据增强，通过微尺度搜索和生物一致性检查，在稀缺配对样本下提升空间转录组预测。

[阅读原文](https://arxiv.org/abs/2611.39556)

## 内容

arXiv:2611.39556v1 Announce Type: new
Abstract: H&E-to-gene-expression prediction for spatial transcriptomics provides a promising approach to characterizing the tissue micro-environment. However, this task is challenged by scarce paired samples, and existing augmentation methods may introduce biologically inconsistent samples that disrupt tissue structure, alter staining, or distort spatial gene-expression relationships. To alleviate data scarcity while preserving biological consistency, we propose MMDA-BCST, a multi-agent data augmentation framework via micro-scale searching for spatial transcriptomics prediction. In MMDA-BCST, augmentation-strategy discovery is formulated as a constrained sequential decision process. Each candidate is generated, evaluated, and checked for biological consistency before acceptance. Agents coordinated through shared memory handle candidate generation, predictive evaluation, and biological-consistency verification. They use positive and negative evidence to avoid redundant probing. We evaluate MMDA-BCST on three spatial transcriptomics datasets with four downstream models and ten augmentation categories. MMDA-BCST improves downstream prediction under scarce paired samples and reduces the risk of biologically inconsistent augmented samples. Ablation results show that gains mainly arise from micro-scale searching rather than from increasing the number of agents. Coordination narrows the search to promising candidates and reduces redundant computation.
