---
title: "RAGrasp: Geometry-Semantic Template Retrieval and Grasp Transfer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.04438"
tags: ["RAGrasp", "抓取迁移", "检索增强"]
---

# RAGrasp: Geometry-Semantic Template Retrieval and Grasp Transfer

提出检索增强抓取流程RAGrasp，用本地采集模板与几何语义检索迁移抓取，实测已知物体20/20、未见物体19/20成功。

[阅读原文](https://arxiv.org/abs/2610.04438)

## 内容

arXiv:2610.04438v2 Announce Type: replace
Abstract: We present RAGrasp, a retrieval-augmented pipeline for planar parallel-jaw grasping from a compact set of locally collected, grasp-annotated RGB-D (color and depth) templates. Unlike task-specific predictors trained primarily on large public or synthetic grasp datasets, RAGrasp requires no end-to-end retraining for a new deployment.Its template memory is constructed from observations collected with the deployment camera, robot, and gripper in the target workspace, thereby aligning stored examples with the local sensing and embodiment conditions. The system uses self-supervised DINOv2 visual fea- tures together with appearance and depth cues to prompt the Segment Anything Model 2 (SAM2), which isolates the query object. A two-stage geometry-semantic retrieval cascade then selects a template, and a confidence gate chooses one of two grasp- transfer estimators. The transferred grasp is refined using mask- support and silhouette-contact constraints before calibrated 2D- to-3D conversion. In real-world trials, RAGrasp achieves 20/20 successful grasps on seen objects and 19/20 on unseen objects. Within the evaluated setting, the results demonstrate deployment- specific grasp adaptation from limited local annotation and tolerance to the tested viewpoint and illumination changes.
