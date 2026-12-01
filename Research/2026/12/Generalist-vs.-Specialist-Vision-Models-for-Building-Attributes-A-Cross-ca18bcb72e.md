---
title: "Generalist vs. Specialist Vision Models for Building Attributes: A Cross-Region Evaluation with Time-Checked Labels"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38962"
tags: ["建筑属性", "视觉模型", "跨区域评估"]
---

# Generalist vs. Specialist Vision Models for Building Attributes: A Cross-Region Evaluation with Time-Checked Labels

比较十种通用与四种专用视觉模型提取建筑属性，发现Claude Sonnet 5.5表现突出，参考数据筛选显著影响评分。

[阅读原文](https://arxiv.org/abs/2611.38962)

## 内容

arXiv:2611.38962v1 Announce Type: cross
Abstract: Evaluating building vulnerability to climate-related hazards requires accurate physical attributes, often missing or outdated in property records. Street-level, aerial, and satellite imagery offer alternative sources, while AI vision models can automate their extraction. However, their reliability across regions and building characteristics remains uncertain. This study evaluates ten general-purpose vision-language models and four specialized models for extracting floor count, construction period, wall and roof materials, and roof shape. We use existing datasets from London, Scotland, Amsterdam, Berlin, Helsinki, San Francisco, Washington, D.C., Houston, and Manila, alongside a new Gainesville, Florida dataset whose county-record labels are screened with LiDAR estimates and building permits.
Results show that no model clearly outperforms Claude Sonnet 5.5, while specialized models remain competitive mainly on selected tasks. Reference-data screening substantially influences measured performance, with floor-classification scores decreasing by six to seven points when LiDAR agreement screening is removed. Aerial imagery improves roof-material classification in some settings, while promptable segmentation models remain competitive for facade-object counting. Model disagreement may also help prioritize manual review. Overall, reliable building-attribute extraction depends on model selection, imagery, task formulation, and reference quality. These findings provide practical guidance for scalable AI-based building characterization supporting preliminary climate-hazard vulnerability assessments.
