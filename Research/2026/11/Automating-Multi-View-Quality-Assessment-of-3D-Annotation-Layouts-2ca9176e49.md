---
title: "Automating Multi-View Quality Assessment of 3D Annotation Layouts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27621"
tags: ["ALQA", "多模态大模型", "标注布局评测"]
---

# Automating Multi-View Quality Assessment of 3D Annotation Layouts

提出基于多模态大模型的多视角3D标注布局质量评估方法，并构建含3216个样本、5视角人工评分的ALQA数据集。

[阅读原文](https://arxiv.org/abs/2611.27621)

## 内容

arXiv:2611.27621v1 Announce Type: new
Abstract: Text labels provide descriptive information about elements in visual scenes. In 3D visualization, the arrangement of these labels and their connections to target locations forms an annotation layout. Assessing layout quality supports comparisons between alternative layouts. However, existing quality measures often focus on specific layout properties and may not fully reflect human judgments of overall quality. Moreover, a layout may appear clear from one viewpoint but suffer from occlusion or clutter from another. To address these issues, we propose a multi-view quality assessment method based on a multimodal large language model (MLLM). We fine-tune a compact MLLM using structured supervision from human ratings to predict a rating for each quality dimension in each view. These ratings are aggregated into view-level and sample-level quality scores. To support training and evaluation, we construct the Annotation Layouts with Quality Assessment (ALQA) dataset, containing 3,216 layout samples from 1,072 3D objects across 13 categories. Each layout is rendered from 5 predefined viewpoints, and each view is independently rated by 3 human raters across 5 quality dimensions. On ALQA, our method agrees more closely with human reference scores than the evaluated MLLM baselines, and a user study demonstrates strong agreement with human preferences in layout ranking.
