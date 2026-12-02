---
title: "Same Patient, Same Disease: One Anatomy-Aware Embedding for 2D-3D Brain MRI Retrieval"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01945"
tags: ["UniAnat", "脑MRI检索", "解剖嵌入"]
---

# Same Patient, Same Disease: One Anatomy-Aware Embedding for 2D-3D Brain MRI Retrieval

提出UniAnat，用解剖结构作为共同参考将2D切片与3D体数据映射到统一嵌入，服务患者与疾病检索。

[阅读原文](https://arxiv.org/abs/2612.01945)

## 内容

arXiv:2612.01945v1 Announce Type: new
Abstract: Retrieving relevant prior cases is a long-standing need in neuroimaging and increasingly the step that grounds retrieval-augmented medical AI in real patient data. For brain MRI, it serves two needs: finding earlier scans of the same patient, and finding other patients with a similar disease. These two notions of similarity diverge: brains that look nearly identical can carry different diagnoses. Both become harder when the query is a few 2D slices and the database holds 3D volumes, since the slices cover only a fraction of the anatomy, and features from 2D and 3D encoders are not directly comparable. We propose UniAnat, which uses brain anatomy as the common reference to map sparse 2D slices and complete 3D volumes into one embedding that serves both needs. Multi-scale spatial encoding preserves the spatial layout of the brain, which facilitates the alignment of slice and volume representations and distinguishes individuals. Anatomical Region Interaction (ARI) locates the same regions in both inputs and models their relationships, which carry disease-related signal. On the same embedding, Anatomy-Guided Clinical Similarity (AGCS) refines disease-relevant ranking using morphometric relationships, leaving identity matching unchanged. Extensive experiments on four brain MRI datasets, including ADNI, OASIS-3, NCANDA, and ABCD, demonstrate that UniAnat achieves state-of-the-art performance in both subject re-identification and disease-relevant retrieval across 2D-to-3D and 3D-to-3D settings, while exhibiting strong cross-dataset generalization.
