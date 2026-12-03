---
title: "Robot Only Looks Once: Advancing ERP-Native Open-Vocabulary Panoramic Referring Segmentation for Embodied Target Acquisition and Inspection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04024"
tags: ["ROLO", "全景分割", "具身目标获取"]
---

# Robot Only Looks Once: Advancing ERP-Native Open-Vocabulary Panoramic Referring Segmentation for Embodied Target Acquisition and Inspection

提出ROLO设定与OV-PRS框架，单张ERP全景即可开放词汇指代分割，并构建OV-PanoReferSeg数据集。

[阅读原文](https://arxiv.org/abs/2612.04024)

## 内容

arXiv:2612.04024v1 Announce Type: new
Abstract: Language-guided robotic inspection requires identifying a specific physical target before navigation, yet limited-field-of-view sensing may require exploratory robot motion. A single equirectangular projection (ERP) panorama provides omnidirectional coverage, but pixel-level grounding remains challenging due to instance ambiguity, panoramic geometry, and open-vocabulary generalization. We introduce Robot Only Looks Once (ROLO), a setting for grounding language-referred targets visible in one initial panorama. To enable this setting, we propose OV-PRS, an ERP-native open-vocabulary panoramic referring segmentation framework. OV-PRS integrates a panorama-native vision-language point prior and multi-layer features to guide class-agnostic mask proposals directly in ERP coordinates, followed by dual-path semantic alignment and learned ranking for instance selection. We also construct OV-PanoReferSeg, containing 4,968 panoramas and 11,013 referring instances across 405 categories, with category-disjoint Base, Novel, and OOD partitions. OV-PRS achieves instance-averaged IoUs of 0.7554, 0.5410, and 0.4695 on these partitions, respectively, improving the Base-Novel harmonic mean from 0.5552 to 0.6305 over the baseline. Real-world quadruped experiments demonstrate depth-assisted target localization and target-directed navigation following single-panorama grounding. The project page is at https://cloudtenacity.github.io/ROLO.
