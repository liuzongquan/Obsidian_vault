---
title: "Learning to Look: A Foundation for Visual Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02053"
tags: ["LOOK任务", "视觉幻觉", "VLM自监督"]
---

# Learning to Look: A Foundation for Visual Understanding

提出自监督LOOK任务检验VLM是否知道输入中何处可见，实验显示现有模型无法定位可见区域。

[阅读原文](https://arxiv.org/abs/2611.02053)

## 内容

arXiv:2611.02053v1 Announce Type: new
Abstract: Vision-language models (VLMs) suffer from visual hallucination, such as saying an object that is not present in an image. We ask a more fundamental question: whether a VLM is even aware of where it is looking before understanding the semantic meaning in the image. We formulate this question as a LOOK task: identifying which parts of its visual input were available to the model. We construct the task in a self-supervised way without manually labeling the available region to the model. Our experiments show that existing VLMs fail to localize the visible region. We further show that fine-tuning VLMs on the proposed LOOK task improves a model's awareness of visual input.
