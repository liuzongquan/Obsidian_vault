---
title: "Zero to Hero: 6DoF Pose Estimation Through Cross-Domain Hard Ensemble Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37182"
tags: ["Z2H", "6DoF位姿估计", "跨域蒸馏"]
---

# Zero to Hero: 6DoF Pose Estimation Through Cross-Domain Hard Ensemble Distillation

提出Z2H跨域硬集成蒸馏，用零样本与仿真教师生成伪标签，训练免真实位姿标注的6DoF估计器。

[阅读原文](https://arxiv.org/abs/2611.37182)

## 内容

arXiv:2611.37182v1 Announce Type: new
Abstract: Supervised 6DoF object pose estimators provide fast inference but require pose annotations or face a synthetic-to-real domain gap. Zero-shot models can estimate poses for unseen objects without object-specific training, but their inference cost limits deployment. We introduce Zero to Hero (Z2H), a cross-domain hard ensemble distillation framework that uses zero-shot and simulation-trained teachers to label real RGB-D images without real pose annotations. Candidate poses are refined against observed depth, filtered by a pretrained binary verifier, and selected by minimum Chamfer distance. An RGB student is then trained on the resulting silver pseudo-labels together with labeled synthetic images, without modifying its architecture or inference procedure. Across the seven core BOP datasets, ZebraPose improves from 72.0 to 75.4 AR without test-scene images and to 77.7 AR when adaptation also uses unlabeled non-target frames from test scenes. In the latter setting, SurfEmb and GDRNPP reach 70.6 and 74.3 AR, exceeding their listed real-ground-truth-supervised counterparts by 3.3 and 1.5 AR points. Under the Self6D++ protocol on LM-O, Z2H reaches 70.4 ADD(-S). Ablations show that refinement and verification make pseudo-labels more effective, while a matched-image comparison finds that the advantage over ground-truth supervision depends on the dataset. Z2H retains RGB-only student inference; depth and teachers are used only to generate training labels. We release both the BOP silver dataset and the Z2H source code to the public domain upon publication of this work.
