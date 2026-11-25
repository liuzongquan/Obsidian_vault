---
title: "GS-Pool: Object-Level Change Detection in 3D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.06688"
tags: ["GS-Pool", "3DGS变化检测", "object pool"]
---

# GS-Pool: Object-Level Change Detection in 3D Gaussian Splatting

提出GS-Pool，用SAM2掩码构建物体池与摄影载体比较两次3DGS重建，PASLCD上mIoU/F1达0.75/0.85。

[阅读原文](https://arxiv.org/abs/2610.06688)

## 内容

arXiv:2610.06688v2 Announce Type: replace
Abstract: Many physical spaces require photographic monitoring of changes to their structure over time. When each visit is reconstructed with 3D Gaussian Splatting (3DGS), a direct comparison of the two reconstructions cannot answer this because training is stochastic and two reconstructions of an unchanged space never coincide. To address this, we propose GS-Pool, which takes two independently reconstructed Gaussian scans of the same space and returns the changed objects in each, together with their change masks. Our method begins by extracting SAM2 masks from the photographs of each visit. These are then lifted onto the Gaussians that render them and merged into an object pool, a collection of 3D objects, so every decision is taken once per object in 3D. We introduce a novel photographic carrier approach, which co-opts the existing 3DGS mechanism. It does so by applying the photographs of the other visit and back-propagating them to the Gaussians that rendered each pixel. We combine this with GS-Diff's geometry and colour terms and our distilled DINOv3 features. This evidence is compared with objects identified as unchanged in both visits to set a change threshold for each scene. On the PASLCD benchmark, GS-Pool achieves mIoU/F1 scores of 0.75/0.85 against 0.64/0.76 for GS-Diff, the strongest offline method for detecting change in 3DGS. Finally, we return each changed object as a set of Gaussians, which can be inspected in 3D.
