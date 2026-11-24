---
title: "GAG-Net: Graph-Based Anatomical Guidance Network for Pharyngeal Area Segmentation in VFSS Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29118"
tags: ["GAG-Net", "VFSS", "咽喉面积分割"]
---

# GAG-Net: Graph-Based Anatomical Guidance Network for Pharyngeal Area Segmentation in VFSS Images

构建首个VFSS咽喉静息面积分割数据集并提出GAG-Net，面积误差8.17%、Dice 0.8862且参数减少67.2%。

[阅读原文](https://arxiv.org/abs/2611.29118)

## 内容

arXiv:2611.29118v1 Announce Type: new
Abstract: Diagnosing sarcopenic dysphagia typically requires costly supplementary imaging such as CT or MRI to assess muscle atrophy, burdening elderly patients. The pharyngeal area at rest (PA\_rest), measurable directly from videofluoroscopic swallowing study (VFSS) images, is a promising biomarker that could eliminate this dependency, but repeated manual measurement has limited its adoption. PA\_rest segmentation is further complicated by indistinct soft-tissue boundaries and clinical rule-based delineation criteria that data-driven models capture only imprecisely. We formulate automated PA\_rest segmentation as a clinically defined measurement task, translating an implicit clinical measurement into an explicit landmark specification and annotation protocol developed with a rehabilitation medicine specialist. Applying this protocol, we constructed, to our knowledge, the first dataset for this task: 2,255 single-center VFSS frames from 137 patients, with PA\_rest contours and seven landmarks verified by a senior specialist. We then introduce GAG-Net, an automated rest-frame measurement pipeline combining deformable convolutions, for irregular pharyngeal boundaries, with a graph-based anatomical guidance module that models the geometric dependencies among landmarks prescribed by the delineation rules. On a patient-level held-out test set (237 frames, 67 patients), GAG-Net achieved the lowest area measurement error (mean absolute percentage error: 8.17% against specialist-verified references; patient-level ICC 0.97) and the highest Dice score (0.8862) among all evaluated methods, with 67.2% fewer parameters and 74% less training memory than the two-stage JOINED model. Integrating clinician-defined anatomical knowledge may enable automated PA\_rest measurement from VFSS images alone, supporting quantitative assessment of sarcopenic dysphagia without supplementary imaging.
