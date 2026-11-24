---
title: "Assembly-JEPA: Using World Models for Fine-Grained Industrial Image Verification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30530"
tags: ["AssemblyJEPA", "工业装配", "世界模型"]
---

# Assembly-JEPA: Using World Models for Fine-Grained Industrial Image Verification

提出Assembly-JEPA自监督世界模型做工业装配验证，在新数据集上AUROC达86.9%。

[阅读原文](https://arxiv.org/abs/2611.30530)

## 内容

arXiv:2611.30530v1 Announce Type: new
Abstract: Automated verification of industrial assembly processes remains a challenging problem due to substantial visual variability, limited availability of labeled defect data, and the fine-grained nature of many assembly errors. Existing approaches often rely on object detection, CAD models, or supervised classification pipelines, which can struggle to generalize across changing products and assembly configurations. In this work, we propose a novel self-supervised assembly verification framework based on Joint Embedding Predictive Architectures (JEPAs). Starting from the JEPA-based world model LeWorldModel, we investigate how the architecture must be adapted to verify the correctness of fine-grained assembly operations. To this end, we formulate assembly verification as a predictive world modeling task operating on before-and-after observations of assembly processes. Experimental results on industrial assembly tasks demonstrate that the proposed approach reliably detects both fine-grained incorrect assembly states and action-state mismatches, achieving an AUROC of 86.9% on a newly introduced assembly verification dataset. These results indicate that JEPA-based predictive representations constitute a promising foundation for robust and data-efficient industrial assembly verification.
