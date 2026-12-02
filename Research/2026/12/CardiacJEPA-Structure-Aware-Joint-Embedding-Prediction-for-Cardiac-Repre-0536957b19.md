---
title: "CardiacJEPA: Structure-Aware Joint Embedding Prediction for Cardiac Representation Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01209"
tags: ["CardiacJEPA", "心脏表征", "JEPA"]
---

# CardiacJEPA: Structure-Aware Joint Embedding Prediction for Cardiac Representation Learning

提出结构感知JEPA框架CardiacJEPA，用区域分割标签引导掩码块预测，跨队列迁移优于Point-JEPA，少量标注下降低容积预测误差约16%。

[阅读原文](https://arxiv.org/abs/2612.01209)

## 内容

arXiv:2612.01209v1 Announce Type: new
Abstract: Recovering complete 3D cardiac surfaces from sparse imaging contours is challenging because cine MRI may contain sparse or misaligned slices, while echocardiographic views require spatial localization. We address a more fundamental problem: learning a transferable cardiac shape representation from heterogeneous reference surfaces. We introduce CardiacJEPA, a structure-aware JEPA framework that uses regional segmentation labels to guide masked patch prediction across multi-centre and multi-vendor cardiac datasets with different annotation schemes. We also condition the encoder on physical scale to retain information relevant to ventricular volumes, align features across cine MRI cohorts, and use staged replay to incorporate whole-heart structures and myocardial tissue annotations, including scar and edema. CardiacJEPA achieves better cross-cohort transfer and label-efficient adaptation than Point-JEPA and Point-MAE. In label-efficient adaptation, the CardiacJEPA reduces EDV and ESV prediction errors by 16.5% and 16.3% with 25% of the training patients with downstream phenotype labels. We also build a cardiac surface completion pipeline, where CardiacJEPA achieves better reconstruction results from sparse short-axis contours and improves volume and ejection-fraction prediction after completion.
