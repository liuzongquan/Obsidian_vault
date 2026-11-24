---
title: "GraspHOI: Full-Body 3D Human-Object Reconstruction with Finger-Level Grasps from a Single In-the-Wild Image"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.28386"
tags: ["GraspHOI", "手指级抓取", "3D人体物体"]
---

# GraspHOI: Full-Body 3D Human-Object Reconstruction with Finger-Level Grasps from a Single In-the-Wild Image

从单张野外图像重建全身3D人-物交互，通过接触感知优化让手指贴合重建物体表面。

[阅读原文](https://arxiv.org/abs/2608.28386)

## 内容

arXiv:2608.28386v3 Announce Type: replace
Abstract: Existing monocular full-body 3D human-object interaction (HOI) methods do not combine category-agnostic object reconstruction with finger-level contact. Their hands may float off or sink into objects, breaking realism in AR/VR environments. We present GraspHOI, the first category-agnostic framework that reconstructs a full-body 3D HOI from a single image and jointly refines the arms and fingers so that the hands meet the reconstructed object surface. GraspHOI reconstructs the body, hands, and object separately with foundation models and places them in a shared metric camera frame through depth-based registration and silhouette alignment. Occlusion-aware contact correspondences seat the object against the hand, and contact-aware optimization refines shoulder, elbow, wrist, and finger rotations while anchoring the joints to the image. We find that with fingers capped near the image estimate, refining them alone is insufficient; freeing the arm removes most of the remaining hand-object gap, since in a full body the arm chain places the hand. In experiments on three datasets, GraspHOI yields more plausible hand-object contact than four baselines and better relative human-object placement than HDM and TeHOR.
