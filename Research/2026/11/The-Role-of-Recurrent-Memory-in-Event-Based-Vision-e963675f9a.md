---
title: "The Role of Recurrent Memory in Event-Based Vision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37880"
tags: ["事件相机", "循环记忆", "状态空间模型"]
---

# The Role of Recurrent Memory in Event-Based Vision

将事件视觉循环检测的梯度视野延长60倍，比较状态空间模型与线性注意力，在Gen1与1Mpx上优于现有方法。

[阅读原文](https://arxiv.org/abs/2611.37880)

## 内容

arXiv:2611.37880v1 Announce Type: new
Abstract: Memory is essential for event-based vision. Event cameras respond to changes in brightness and objects with little motion relative to the camera can generate few events. Detection thus relies on memory from earlier observations. Prior recurrent detectors address this challenge, but truncate backpropagation through time to approximately one second of events. We lift this limit with a $60\times$ longer gradient horizon and train decoupled temporal modules on frozen spatial features. To process temporal information, we compare recently proposed state-space models and stateful linear attention variants, which differ in their update rules governing what the model can retain and forget over time, as well as in their state-tracking capabilities. We introduce an event-based shell game to inspect permutation tracking performance, which has been linked to improved reasoning capabilities in large language models. We find that models that perform best in this controlled setting are also the strongest detectors on event recordings, particularly when current evidence is insufficient. Stacking these recurrent blocks with depth-scaled training further improves detection, in line with theoretical guarantees established for state tracking. The resulting detector outperforms existing methods on Gen1 and 1Mpx.
