---
title: "Hide and Seek: HIDE Concepts to SEEK explanations for black box models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13935"
tags: ["Hide and Seek", "概念归因", "黑盒模型"]
---

# Hide and Seek: HIDE Concepts to SEEK explanations for black box models

提出HnS概念级归因方法，用视觉语言模型检索概念对齐图像并掩码后测量黑盒模型输出变化，无需模型权重或标注概念数据集。

[阅读原文](https://arxiv.org/abs/2610.13935)

## 内容

arXiv:2610.13935v3 Announce Type: replace-cross
Abstract: Interpreting machine learning model predictions is a central challenge, particularly for black-box vision models. Concept-based attribution methods interpret models using human-understandable concepts. Existing concept-based methods can only interpret classification and regression models. They require access to model weights or large concept-annotated datasets, and most methods cannot provide image-level attribution. We propose Hide and Seek (HnS), a new method for concept-level attribution that does not require access to model weights or labeled concept datasets. HnS can interpret a wide range of vision models. Given a concept and image set, HnS retrieves concept-aligned images using a vision-language model, localizes the concept within each image, masks the localized region, and measures attribution from the change in the black-box model's output between the original and masked images. This enables faithful attribution by directly measuring the model's behavior and supporting local attributions. We validated HnS on CelebA and COCO-Stuff. Compared to existing methods, HnS showed better agreement with ground-truth attributions. We demonstrated the applicability of HnS on diverse tasks, including image captioning and satellite image segmentation, where no existing concept attribution method can be used. We provided our anonymous code in the supplementary material.
