---
title: "Intervenable Concept Dynamics for Video Activity Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00020"
tags: ["TRACE-CBM", "概念瓶颈", "视频预测"]
---

# Intervenable Concept Dynamics for Video Activity Forecasting

提出TRACE-CBM，用稀疏时空图预测概念演化并支持推理时编辑概念以影响视频活动预测。

[阅读原文](https://arxiv.org/abs/2611.00020)

## 内容

arXiv:2611.00020v2 Announce Type: replace-cross
Abstract: Concept bottleneck models route predictions through human-understandable concepts, making their intermediate states inspectable and editable. Extending this model family to forecasting requires modeling how concept activations evolve over time as objects, actions, and their interactions change, yet existing CBMs ground concepts only in observed inputs and do not forecast their future evolution. We study this problem using videos of ongoing activities and forecast future activities through a named-concept state. We propose TRACE-CBM (Temporal Relational Activity Concept Evolution), which first refines observed concept activations with sparse spatio-temporal graphs. It then recursively predicts future concept states, conditioning each transition on the prior activity distribution, and decodes both observed and predicted states with a shared activity classifier. At inference time, the model supports editing concept values, activity activations, and learned edges without parameter updates, exposing the relational spatio-temporal dependencies used for forecasting. Across multiple datasets, TRACE improves observed-activity accuracy over concept-based methods and stays close to matched black-box forecasters in forecast accuracy. Intervention experiments show that concept edits correct part of the initially incorrect forecasts without flipping initially correct ones, and that activity-belief edits can steer forecasts toward a requested activity. Code: https://github.com/patrick-knab/TRACE-CBM
