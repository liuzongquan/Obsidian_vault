---
title: "Controllable Multi-Object Insertion for Detection Data Augmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26922"
tags: ["SceneP2F", "检测数据增广", "可控物体插入"]
---

# Controllable Multi-Object Insertion for Detection Data Augmentation

提出两阶段框架SceneP2F实现类别与数量可控的物体插入用于检测数据增广，在UAVDT、VisDrone、BDD100K上优于通用编辑器。

[阅读原文](https://arxiv.org/abs/2610.26922)

## 内容

arXiv:2610.26922v1 Announce Type: new
Abstract: Controllable object insertion provides a targeted approach to augmenting object detection datasets that require category--count fidelity, annotation alignment, and source-content preservation beyond visual realism. Several approaches have been proposed to address this grand challenge, but most suffer from different constraints in precise category--count requests and visual consistency, limited coordination across categories and instances, and poor localization of multiple objects of specific category and count. We design SceneP2F, a two-stage trainable framework that connects scene-aware joint planning with layout-aligned generation leveraging explicit instance-level layouts. SceneP2F consists of two novel designs. The first is ScenePlan which allocates one class-labeled query per requested instance, jointly predicts scene-compatible object centers, and separately estimates box sizes conditioned on the planned centers and scene context. The second is SceneAlign-Fill which combines geometry- and appearance-aware conditioning, box--class-guided regional attention, and an annotation-region-weighted flow-matching objective to render the planned objects while limiting unintended changes to source content. Extensive experiments on three challenging benchmarks UAVDT, VisDrone, and BDD100K show that SceneP2F outperforms representative general-purpose editors and object-insertion methods consistently, demonstrating the value of coordinating instance-level planning and generation for category-targeted detection augmentation.
