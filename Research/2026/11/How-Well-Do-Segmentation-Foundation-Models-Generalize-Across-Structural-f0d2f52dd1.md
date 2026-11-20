---
title: "How Well Do Segmentation Foundation Models Generalize Across Structural and Functional Medical Imaging?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.07643"
tags: ["分割基础模型", "PET/CT", "医学影像"]
---

# How Well Do Segmentation Foundation Models Generalize Across Structural and Functional Medical Imaging?

构建490例PET/CT与464例PET/MRI的UMD数据集，评测分割基础模型跨模态泛化能力。

[阅读原文](https://arxiv.org/abs/2602.07643)

## 内容

arXiv:2602.07643v3 Announce Type: replace
Abstract: Segmentation foundation models offer reusable tools for universal medical-image segmentation, but their development and evaluation have largely centered on structural CT and MRI imaging. Functional imaging such as PET provides complementary metabolic information yet remains less studied and validated. Moreover, existing evaluations often involve different datasets and tasks, making modality-associated variation difficult to distinguish from differences in segmentation targets and data distributions. To enable a more direct comparison, we introduce UMD, a whole-body multi-organ dataset comprising 490 PET/CT and 464 PET/MRI examinations with 13 annotated organs (approximately 675,000 2D slices and 12,000 3D organ annotations). UMD evaluates structural and functional images separately on corresponding organs within the same examination, reducing variation in patient anatomy and target selection. We benchmark the out-of-the-box segmentation capabilities of five representative 3D foundation models on UMD. Overall, most evaluated models show limited PET segmentation performance, and some configurations also yield near-zero overlap on CT or MRI under the evaluated workflows. These findings highlight the need to assess tool applicability across different imaging conditions and identify opportunities for cross-modality generalization. UMD provides a paired data resource and evaluation setting for this investigation.
