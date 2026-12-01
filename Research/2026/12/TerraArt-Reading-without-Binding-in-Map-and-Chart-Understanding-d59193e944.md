---
title: "TerraArt: Reading without Binding in Map and Chart Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38849"
tags: ["TerraArt", "图表理解", "标签绑定"]
---

# TerraArt: Reading without Binding in Map and Chart Understanding

提出标签放置探针，发现VLM能读出地图图表标签却绑定到最近元素，GPT-6.1在冲突项准确率由0.986降至0.586。

[阅读原文](https://arxiv.org/abs/2611.38849)

## 内容

arXiv:2611.38849v1 Announce Type: new
Abstract: We ask whether vision-language models (VLMs) can understand maps and charts. We take understanding to mean binding each printed number to the geometric element it labels, a line, a point or a region, and reasoning from that binding; reading the number alone is not enough. Our label-placement probes test this binding with contour plots in which every printed value stays on its own line and only which value lies nearest a query point changes. GPT-6.1 Sol answered 0.986 of the control items correctly, where the nearest label belongs to the innermost line around the query point, but only 0.586 of the conflict items, where it belongs to the next line outward; in post hoc runs, Claude Opus 5.5 fell from 0.96 to 0.48 and Claude Fable 5.2 from 0.99 to 0.75. In a post hoc analysis, conflict accuracy was below chance (one-sided, uncorrected) in 9 of the 12 open and GPT models, so most models follow the nearest label rather than guess. In most models the drop is not a misreading, since it remained on items whose two values the model had transcribed correctly. The same placement also lowered accuracy on isobar charts, scatter plots with group labels and contour maps drawn from real terrain. Not one of 11 training-free interventions and tools removed the drop in any open model, and upscaling the whole image by two left it in place in all seven open models with a significant drop. LoRA fine-tuning on contour plots removed the drop there in three of four runs but not on figure types that were not in its training data. On terrain maps, the same placement changed the answer to whether a trail crosses a given contour line in seven of the ten open models that we tested. Current VLMs thus read the labels of maps and charts but tend to bind them to the nearest element.
