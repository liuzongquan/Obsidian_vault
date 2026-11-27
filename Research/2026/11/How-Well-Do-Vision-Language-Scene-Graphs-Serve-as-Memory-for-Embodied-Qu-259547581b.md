---
title: "How Well Do Vision-Language Scene Graphs Serve as Memory for Embodied Question Answering?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34745"
tags: ["场景图记忆", "具身问答", "可答性"]
---

# How Well Do Vision-Language Scene Graphs Serve as Memory for Embodied Question Answering?

论文定义场景图可答性指标，发现视觉语言场景图记忆在模拟多房间与真实视频测试中仍存在证据保留问题。

[阅读原文](https://arxiv.org/abs/2611.34745)

## 内容

arXiv:2611.34745v1 Announce Type: cross
Abstract: Embodied QA needs memory, but answer accuracy mixes retained evidence, reading errors and question priors. For a simulated multi-room scene-graph pipeline we define answerability: the fraction of questions a fixed rule-based reader answers correctly from the graph alone. The baseline recovers 24.1% of visible object types and its room labels flicker. Four targeted repairs double recall, raise answerability from 27.2% to 37.4%, and improve retrained QA from 71.4% to 75.9%, yet better object F1 can lower answerability. A question-type prior beats this reader on every predicted graph. In one real-video test, graph memory lowers accuracy. These exploratory findings favour scoring retained evidence alongside accuracy.
