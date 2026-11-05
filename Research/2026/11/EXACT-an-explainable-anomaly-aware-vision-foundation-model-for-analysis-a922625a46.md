---
title: "EXACT: an explainable anomaly-aware vision foundation model for analysis of 3D chest CT"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.24146"
tags: ["EXACT", "3D胸部CT", "可解释基座模型"]
---

# EXACT: an explainable anomaly-aware vision foundation model for analysis of 3D chest CT

提出可解释异常感知3D胸部CT基座模型EXACT，用2.5万扫描-报告对做弱监督预训练，输出体素级异常图并在多中心优于现有3D医学基座模型。

[阅读原文](https://arxiv.org/abs/2604.24146)

## 内容

arXiv:2604.24146v2 Announce Type: replace
Abstract: Chest computed tomography (CT) is central to the detection and management of thoracic disease, yet the growing scale and complexity of volumetric imaging increasingly exceed what can be addressed by scan-level prediction alone. Clinically useful AI for CT must not only recognize disease across the whole volume, but also localize abnormalities and provide interpretable visual evidence. Existing vision-language foundation models typically compress scans and reports into global image-text representations, limiting their ability to preserve spatial evidence and support clinically meaningful interpretation. Here we developed EXACT, an explainable anomaly-aware foundation model for three-dimensional chest CT that learns spatially resolved representations from paired clinical scans and radiology reports. EXACT was pre-trained on 25,692 CT-reports pairs using anatomy-aware weak supervision, jointly learning organ segmentation and multi-instance anomaly localization without manual voxel-level annotations. The resulting organ-specific anomaly-aware maps assign each voxel a disease-specific anomaly score confined to its corresponding anatomy, jointly encoding lesion extent and organ-level context. In retrospective multinational and multi-center evaluations, EXACT showed broad and consistent improvements across clinically relevant CT tasks, spanning multi-disease diagnosis, zero-shot anomaly localization, downstream adaptation, and visually grounded report generation, outperforming existing three-dimensional medical foundation models. By transforming routine clinical CT scans and free-text reports into explainable voxel-level representations, EXACT establishes a scalable paradigm for trustworthy volumetric medical AI.
