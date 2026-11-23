---
title: "Show Me the Answer: Visual Grounding on Dashboards"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27355"
tags: ["VGD-Net", "仪表盘", "视觉定位"]
---

# Show Me the Answer: Visual Grounding on Dashboards

提出两阶段VGD-Net与VGD-Bench，先检索图表再图内定位，平均IoU 57.06、成功率66.82，优于多模态基线。

[阅读原文](https://arxiv.org/abs/2611.27355)

## 内容

arXiv:2611.27355v1 Announce Type: cross
Abstract: Natural language interaction has become an increasingly important paradigm for accessing complex visual information systems. In visual data analytics environments, such as dashboards, a key capability is to ground user queries to specific visual elements, enabling systems to identify the visual evidence relevant to the query. However, existing visual grounding research has primarily focused on natural images, while grounding in dashboards remains underexplored due to their complex multi-chart layouts and fine-grained visual elements. In this paper, we study the task of Visual Grounding on Dashboards (VGD): Given a dashboard screenshot and a natural language query, the goal is to localize the visual element corresponding to the query using a bounding box. We propose VGD-Net, a two-stage grounding framework that reflects how users typically locate information in dashboards, by first performing query-aware chart retrieval and then fine-grained in-chart grounding. To systematically evaluate VGD-Net's performance on this task, we construct VGD-Bench, a benchmark specifically designed for VGD, covering three complementary settings: chart retrieval, in-chart grounding, and overall VGD. Experimental results show that our two-stage VGD-Net outperforms strong multimodal baselines on the VGD task, achieving a mean IoU of 57.06 and a success rate of 66.82, while also delivering superior performance over existing methods in both stages of chart retrieval and in-chart grounding. These results highlight the value of stage decomposition for reliable and interpretable VGD, and its potential to support query-driven visual analysis.
