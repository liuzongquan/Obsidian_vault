---
title: "UniMedMICS: Generalizing Training-free Universal Multimodal In-Context 3D Medical Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01001"
tags: ["UniMedMICS", "3D医学分割", "上下文分割"]
---

# UniMedMICS: Generalizing Training-free Universal Multimodal In-Context 3D Medical Image Segmentation

提出免训练的UniMedMICS框架，融合配准、特征匹配与视觉语言先验生成提示，实现跨域跨模态3D医学上下文分割。

[阅读原文](https://arxiv.org/abs/2612.01001)

## 内容

arXiv:2612.01001v1 Announce Type: new
Abstract: In-context segmentation promises to segment novel structures from a single annotated exemplar, but existing methods remain brittle for 3D medical volumes, especially under cross-domain and cross-modal shifts. We introduce UniMedMICS, a training-free framework for universal multimodal in-context 3D medical image segmentation. Our key idea is to disentangle contextual prior generation from final mask prediction: instead of directly transferring support-query correspondences into a segmentation output, UniMedMICS first aggregates complementary context cues and then converts them into dense prompts for an off-the-shelf interactive segmentation model. Specifically, we combine structural priors from test-time optimized registration, domain-invariant semantic correspondences from localized feature matching, and anatomy-aware global priors from vision-language and spatial context models. To improve robustness under severe distribution shift, we further introduce a lightweight quality-control mechanism that scores and filters unreliable context branches before fusion. The resulting fused context is transformed into multi-axial positive and negative scribbles and bounding-box prompts for full-resolution 3D inference with nnInteractive. Across seven datasets spanning CT, MRI, abdominal, cardiac, and pelvic anatomies, UniMedMICS achieves state-of-the-art performance on intra-dataset, cross-domain, and cross-modal in-context segmentation, including challenging CT-MRI transfer settings. Our results establish UniMedMICS as a practical and scalable recipe for annotation-efficient 3D medical segmentation. Source codes are at: https://github.com/ucsdbiag/UniMedMICS
