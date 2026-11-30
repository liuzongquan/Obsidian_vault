---
title: "PREP: Predictive Polymorphic Memory for Long-form Egocentric Videos"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37686"
tags: ["PREP", "第一视角视频", "流式记忆"]
---

# PREP: Predictive Polymorphic Memory for Long-form Egocentric Videos

PREP以多态概念树与预测式提问两分支构建流式第一视角视频记忆，五个基准达最优，存储低于1MB每小时。

[阅读原文](https://arxiv.org/abs/2611.37686)

## 内容

arXiv:2611.37686v1 Announce Type: cross
Abstract: Long-form memory is crucial for egocentric video understanding and its applications in augmented reality and robotics, since questions often hinge on what happened, who was involved, when, and where, minutes or hours earlier. However, existing memory methods are too specialized. Episodic methods lose visual and spatial detail, while spatial methods ignore events and time. None holistically outperforms a general-purpose vision-language model (VLM), and most cannot process streaming video or require hundreds of megabytes per hour. We propose PREP, a streaming memory framework with two branches. The polymorphic branch organizes memory as an evolving tree of concepts, from one-time events to abstract routines. The predictive branch poses challenges about incoming frames, answers them from memory, and forwards the results to the polymorphic branch, which incorporates missing information or reinforces existing knowledge. Built entirely from training-free VLM agents, PREP achieves state-of-the-art results on five episodic and spatial egocentric benchmarks, runs on streaming video in real time, and uses under 1MB/hour of storage. Our analysis shows that PREP retrieves correct evidence more often than competing methods, while nodes summarizing recurring patterns improve accuracy and efficiency. Project page: http://prep.insait.ai.
