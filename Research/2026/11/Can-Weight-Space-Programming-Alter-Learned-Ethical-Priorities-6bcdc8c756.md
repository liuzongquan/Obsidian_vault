---
title: "Can Weight-Space Programming Alter Learned Ethical Priorities?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24330"
tags: ["权重编辑", "伦理优先级", "YOLO11n"]
---

# Can Weight-Space Programming Alter Learned Ethical Priorities?

研究权重编辑能否改变模型对承诺与收益的取舍，六次训练中目标冲突选择正确率100%与83.3%，并在YOLO11n上做初步验证。

[阅读原文](https://arxiv.org/abs/2611.24330)

## 内容

arXiv:2611.24330v1 Announce Type: cross
Abstract: We investigate whether a weight edit can alter how a model trades off honoring a commitment against benefiting more people. In a concept-supervised text model, we alter fitted choice weights so that the benefit required to override a formal pledge is larger than for an ordinary promise. Across six independently trained text readers, the edit selects the larger group in both orders on 100% of targeted ordinary conflicts and 83.3% of targeted formal conflicts. It preserves the source model's success rates on smaller conflicts and its factual accuracy. The remaining formal-conflict failures coincide with errors reading a beneficiary number. A separate classifier demonstrates why this distinction matters: reusing a factual answer passes an unconditional choice test but fails to preserve small-gap promises. In a YOLO11n pilot on COCO128, a bias edit increased small-target matches from 3/43 to 9/43, and an equivalent score calibration reproduced the retained detections. These exploratory results show a way to test selective changes to learned priorities in a model with an exposed trade-off mechanism. Whether the method can discover such changes in less structured language models remains open.
