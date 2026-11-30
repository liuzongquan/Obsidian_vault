---
title: "BRepJEPA: Predictive Self-Supervised Learning on Heterogeneous B-Rep Graphs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35067"
tags: ["BRepJEPA", "B-Rep预训练", "自监督"]
---

# BRepJEPA: Predictive Self-Supervised Learning on Heterogeneous B-Rep Graphs

提出首个面向B-Rep的联合嵌入预测预训练方法BRepJEPA，在四项任务上冻结编码器表现均最强。

[阅读原文](https://arxiv.org/abs/2611.35067)

## 内容

arXiv:2611.35067v1 Announce Type: cross
Abstract: We introduce BRepJEPA, the first joint-embedding predictive pretraining method for B-Reps. Unlike existing reconstruction-based methods for CAD, BRepJEPA predicts the latent representations of masked boundary loops, oriented edges, region boundaries, and faces from the rest of the solid. Our targets average normalized states across all layers of an exponential-moving-average teacher, while a sketched isotropic-Gaussian regularizer prevents dimensional collapse. We pretrain on 100k ABC solids and evaluate on four tasks against BRepMAE, Brep2Shape, UV-Net, and Graph-JEPA using their official implementations. BRepJEPA is the strongest of the evaluated frozen encoders on every task, with the largest margins when labels are scarce. Ablations show that multi-depth targets contribute most of the gain and that topology-defined targets provide additional improvements. These results establish latent prediction as an effective means of pretraining B-Rep encoders.
