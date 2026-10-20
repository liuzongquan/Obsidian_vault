---
title: "An Anatomy-Aware Staged Pipeline for Vessel-Specific Intracranial Aneurysm Segmentation in CT and MR Angiography"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24011"
tags: ["动脉瘤分割", "多阶段流水线", "TopAneu"]
---

# An Anatomy-Aware Staged Pipeline for Vessel-Specific Intracranial Aneurysm Segmentation in CT and MR Angiography

为TopAneu 2026提出六阶段解剖感知流水线，实现血管特异颅内动脉瘤分割。

[阅读原文](https://arxiv.org/abs/2610.24011)

## 内容

arXiv:2610.24011v1 Announce Type: cross
Abstract: The TopAneu 2026 challenge requires intracranial aneurysms to be segmented at the voxel level and assigned to one of more than fifty vessel-specific classes, on CT and MR angiography alike. We address it with a six-stage anatomy-aware pipeline rather than a single segmentation network. A logistic-regression classifier routes each scan to a modality-specific branch; networks segment the vasculature, first as a binary mask and then over the full 36-class arterial taxonomy; a candidate localiser turns raw angiography and vessel priors into suspicious regions; a candidate-centred network segments the lesion in each crop; connected components become instances; and a per-instance classifier assigns each its anatomical location. Two principles organise the design. Whenever an upstream model output becomes a downstream training input it is generated out-of-fold, so no stage trains on unrealistically clean predictions of itself. And the anatomical decision is made once per lesion rather than once per voxel, which fits the data: of 406 connected aneurysm components in the full release, 405 carry exactly one location label. Task 1 is read off the Task 2 mask, making the two consistent by construction. We report stage-wise performance and a five-part ablation isolating what vessel priors and class-aware sampling contribute at each stage.
