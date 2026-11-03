---
title: "GaussFlaw: Fine-Grained Perceptual Diagnosis for 3D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02767"
tags: ["GaussFlaw-80K", "3DGS伪影诊断", "GeoCritic"]
---

# GaussFlaw: Fine-Grained Perceptual Diagnosis for 3D Gaussian Splatting

发布含8万伪影区域标注的3DGS细粒度诊断数据集，并提出几何引导多任务模型定位并分类伪影。

[阅读原文](https://arxiv.org/abs/2611.02767)

## 内容

arXiv:2611.02767v1 Announce Type: new
Abstract: 3D Gaussian Splatting (3DGS) enables photorealistic novel- view synthesis with real-time rendering, yet fine-grained di- agnosis of its rendering artifacts remains challenging. These artifacts are typically spatially localized and exhibit diverse degradation patterns, making them difficult to character- ize using global quality metrics and image-level assessment benchmarks, which provide no explicit indication of where they occur or what types of artifacts they represent. To ad- dress this limitation, we introduce GaussFlaw-80K, the first large-scale dataset for fine-grained perceptual diagnosis in 3DGS. Constructed through a model-assisted human-in-the- loop pipeline, GaussFlaw-80K contains 80,049 artifact re- gions across 14,289 rendered images, each annotated with a pixel-level mask and one of eight flaw labels spanning ge- ometric, blending, and photometric degradations. These an- notations turn 3DGS artifact diagnosis into an explicit and measurable task. Building on this dataset, we propose Ge- oCritic, a geometry-guided multi-task model that integrates RGB appearance with depth-derived cues to jointly localize artifacts and classify their flaw types. Beyond evaluation, we further demonstrate the downstream benefits of fine-grained diagnosis through three complementary targeted operations: Gaussian densification, attribute correction, and outlier prun- ing. Experiments show that GeoCritic achieves an AUC-J of 0.9507 and an Acc@1 of 80.08%, while diagnosis-guided re- finement improves all reported global and crop-level metrics across diverse datasets and 3DGS backbones.
