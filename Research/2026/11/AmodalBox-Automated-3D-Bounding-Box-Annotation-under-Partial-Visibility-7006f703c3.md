---
title: "AmodalBox: Automated 3D Bounding Box Annotation under Partial Visibility"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10821"
tags: ["AmodalBox", "3D框标注", "部分可见"]
---

# AmodalBox: Automated 3D Bounding Box Annotation under Partial Visibility

AmodalBox用生成3D资产作非模态先验自动标注部分可见物体，nuScenes检测提升14.1 mAP。

[阅读原文](https://arxiv.org/abs/2611.10821)

## 内容

arXiv:2611.10821v1 Announce Type: new
Abstract: Recent progress in vision foundation models (VFMs) has made automated open-vocabulary 3D bounding box annotation increasingly feasible by jointly leveraging LiDAR point clouds and images. However, partial observations remain a major challenge in sparse driving scenes, where visible LiDAR points often cover only a small fraction of the object's surface and provide insufficient cues for estimating its full spatial extent. As a result, existing methods often produce mislocalized boxes or leave objects unlabeled. To address this limitation, we propose \textbf{\Ours{}}, an automated annotation framework that leverages image-generated 3D assets as amodal geometric priors for partially observed objects. By establishing correspondences between input images and rendered views of 3D assets, \Ours{} robustly aligns canonical amodal geometry with partially observed world-space LiDAR point clouds. To improve temporal consistency and reduce computational cost, \Ours{} generates a single asset per instance, estimates its metric scale once at a single frame and propagates it across frames for dynamic instances, and aggregates multi-frame observations for static instances. 3D object detectors trained on annotations from \Ours{} improve performance over strong baselines by 14.1 mAP on the nuScenes dataset and by 12.45 AP at IoU 0.5 for the vehicle class on the Waymo Open Dataset (WOD). Our project page is available at: \href{https://oliver0922.github.io/AmodalBox/}{https://oliver0922.github.io/AmodalBox/}
