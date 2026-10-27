---
title: "Revisiting Vehicle Color Recognition in Long-Tailed Surveillance Scenarios"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.13625"
tags: ["车辆颜色识别", "长尾分布", "合成数据"]
---

# Revisiting Vehicle Color Recognition in Long-Tailed Surveillance Scenarios

研究长尾监控场景车辆颜色识别，合成数据增强使宏平均准确率提升8.2个百分点。

[阅读原文](https://arxiv.org/abs/2606.13625)

## 内容

arXiv:2606.13625v2 Announce Type: replace
Abstract: Vehicle color recognition is an important cue for vehicle identification in surveillance systems, especially when license plates are illegible due to low resolution, occlusion, motion blur, or poor illumination. However, real-world vehicle color distributions are highly imbalanced, making overall accuracy insufficient to assess performance on rare but operationally relevant colors. This paper presents a comprehensive study of vehicle color recognition under severe class imbalance using UFPR-VeSV, a challenging real-world surveillance dataset. We investigate synthetic minority-class augmentation through two off-the-shelf generative strategies: text-conditioned image generation with RunDiffusion/JuggernautXL and image-conditioned color editing with Gemini 2.0 Flash. The curated synthetic data are combined with modern visual representations, loss reweighting, learning-rate scheduling, color-safe augmentation, foreground-aware preprocessing, and ensemble fusion. The bestperforming approach achieves 94.6% micro accuracy and 79.7% macro accuracy, improving macro accuracy by 8.2 percentage points over recent literature. A manual error analysis further shows that many remaining failures are visually ambiguous even for human annotators, highlighting the practical limits of color-based vehicle identification in unconstrained surveillance imagery. The generated images and source code are publicly available at https://github.com/viniciusorru/vcr-synthetic
