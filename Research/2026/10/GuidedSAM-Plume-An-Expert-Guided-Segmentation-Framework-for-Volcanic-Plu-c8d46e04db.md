---
title: "GuidedSAM-Plume: An Expert-Guided Segmentation Framework for Volcanic Plumes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 67
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29825"
tags: ["GuidedSAM", "火山羽流", "SAM2"]
---

# GuidedSAM-Plume: An Expert-Guided Segmentation Framework for Volcanic Plumes

开源专家引导分割框架GuidedSAM-Plume，基于SAM2空间提示实现火山羽流与云的交互式分割，无需重训练。

[阅读原文](https://arxiv.org/abs/2610.29825)

## 内容

arXiv:2610.29825v1 Announce Type: new
Abstract: Quantitative analysis of environmental phenomena increasingly relies on image-based measurements. In volcanology, the geometric characterization of volcanic plumes and clouds from RGB images remains hindered by the scarcity of dedicated segmentation solutions and partially handcrafted annotations remain widely prevalent. We present GuidedSAM-Plume, an open-source expert-guided framework tailored for the interactive segmentation of volcanic plumes and clouds. It leverages the zero-shot, spatial prompt-based capabilities of SAM2. The framework was thoroughly validated on a challenging dataset through dedicated segmentation metrics and field-relevant volcanological descriptors. From minimal user inputs, it is able to significantly increase performance compared to fully automatic dedicated solutions while preserving the reliability of derived volcanological parameters. The absence of retraining requirements lowers adoption barriers within the volcanological community, and the framework's demonstrated suitability for complex, diffuse plume-shaped phenomena extends its applicability to broader environmental science domains. The re-annotated dataset, produced under the guidance of expert volcanologists within the proposed framework, ultimately yields a more standardized release. The framework and accompanying dataset are made available at https://github.com/tad-damo/GuidedSAM-Plume.
