---
title: "PHANTESA: Projection Harmonizes Anatomical Non-paired Trajectories, Enforcing Subject-specific Alignment for Synthesizing Missing Scans from Brain MRI"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37448"
tags: ["PHANTESA", "医学图像合成", "无配对投影"]
---

# PHANTESA: Projection Harmonizes Anatomical Non-paired Trajectories, Enforcing Subject-specific Alignment for Synthesizing Missing Scans from Brain MRI

提出PHANTESA，用时间索引投影连接两个流模型，在无配对数据下合成缺失脑部扫描。

[阅读原文](https://arxiv.org/abs/2611.37448)

## 内容

arXiv:2611.37448v1 Announce Type: new
Abstract: Synthesizing one type of scan from another is usually learned from paired scans of the same subjects, which few cohorts provide. Without pairs, a model can fit the target population but cannot decide which target scan each subject receives. Accordingly, we propose PHANTESA. It learns one time-indexed projection between two flow-based generative models, each trained on one scan type alone, held to the target population and pulled toward a pseudo-target built from the source scan and the target population's statistics alone. We apply PHANTESA where a patient's record lacks one of the scans that a clinical decision reads together, and synthesize the missing scan from the routine MRI for three scan types: amyloid PET to confirm amyloid pathology, T2-weighted MRI (T2) to delineate the edema and infiltrating tumor around a glioma's enhancing core, and a perfusion map to help distinguish treatment effects from tumor progression. We test whether each synthetic scan yields the imaging biomarker of the real scan. On T2 from BraTS, a tumor segmenter reads the whole tumor from PHANTESA's synthetic scan almost as well as from the paired models', and on perfusion from UPENN-GBM its map follows the tumor's blood volume as closely as theirs. Yet on amyloid PET from ADNI and OASIS-3, no model, paired or unpaired, reads amyloid burden from MRI. Even trained on each subject's real target, the projection stays well below the paired models on T2 and perfusion, where the limit is the projection's objective and application. On amyloid PET it comes close to them, and every model is held back because structural MRI does not show the amyloid uptake. Synthesis can therefore grow through a better projection where the routine MRI contains the information of the features that the target scan shows and through an input beyond the MRI where it does not, measured by imaging biomarkers beside image fidelity.
