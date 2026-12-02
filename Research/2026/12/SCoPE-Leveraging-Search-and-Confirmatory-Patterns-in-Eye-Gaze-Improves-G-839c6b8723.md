---
title: "SCoPE: Leveraging Search and Confirmatory Patterns in Eye-Gaze Improves Gaze-Guided Medical Image Analysis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00189"
tags: ["SCoPE", "眼动引导", "医学影像"]
---

# SCoPE: Leveraging Search and Confirmatory Patterns in Eye-Gaze Improves Gaze-Guided Medical Image Analysis

提出区分探索与确认阶段的眼动预测器SCoPE并构建EGG基准，替代真实眼动使病灶定位IoU从12.04%升至21.01%。

[阅读原文](https://arxiv.org/abs/2612.00189)

## 内容

arXiv:2612.00189v1 Announce Type: new
Abstract: Image-based medical diagnosis involves distinct phases of visual attention, including exploratory search for potential abnormalities and focused inspection of diagnostic evidence. Despite their distinct visual characteristics, existing gaze prediction models do not explicitly distinguish between these phases. We introduce SCoPE, a finding-conditioned gaze predictor that models the distinct spatial characteristics of search and confirmation through phase-aware fixation history and specialized prediction heads, while text-conditioned evidence grounding guides confirmatory fixations toward finding-relevant regions. To enable such phase-aware supervision, we derive the Evidence-Grounded Gaze (EGG) benchmark, which distinguishes exploratory search from evidence confirmation in radiologist scanpaths. SCoPE outperforms existing gaze predictors in scanpath similarity and evidence-region recall. By combining exploratory search with finding-specific evidence confirmation, its predicted scanpaths can provide structured gaze guidance for downstream medical image analysis without requiring recorded eye tracking data on target datasets. Replacing conventional sentence-aligned radiologist gaze with these predictions improves performance across three downstream tasks, raising abnormality localization IoU from 12.04% to 21.01%, CT slice prioritization Hit@10 from 51.57% to 58.19%, and modestly improving zero-shot classification macro F1 from 56.99% to 57.63%. Project page: https://michaelgloeckler.github.io/scope/
