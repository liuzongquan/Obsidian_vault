---
title: "ReactWorld: Structuring Interaction Responses for Embodied Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06120"
tags: ["ReactWorld", "具身视频生成", "交互响应场"]
---

# ReactWorld: Structuring Interaction Responses for Embodied Video Generation

提出ReactWorld具身视频生成模型，用结构化交互响应预测引导生成，RBench平均分77.51，超PhysisForcing 3.29分。

[阅读原文](https://arxiv.org/abs/2611.06120)

## 内容

arXiv:2611.06120v1 Announce Type: new
Abstract: Embodied video world models predict scene changes caused by robot actions, yet generated object responses may remain inconsistent with task intent and contact dynamics. Critical responses in embodied scenes often concentrate in local regions and specific time intervals. Inspired by chain-of-thought reasoning, we introduce ReactWorld, an embodied video generation model guided by structured interaction anticipation. In the generation backbone's feature space, an interaction response field predictor anticipates how the interaction will unfold, explicitly describing participant roles, future motion response intensity, and local motion changes. A response feedback adapter forms increments to object features from the difference between the object branch's outputs with predicted and zeroed local dynamics inputs. It also converts predicted displacements into positional biases for temporal attention. These two mechanisms guide object feature updates and information retrieval across frames, respectively. Through interaction anticipation and generative feedback, ReactWorld achieves an average score of 77.51 on RBench, outperforming PhysisForcing by 3.29 points with improvements in all nine categories. On EZS-Bench, it achieves a Domain score of 86.98 and an average score of 81.87.
