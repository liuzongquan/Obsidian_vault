---
title: "EgoWitness: Benchmarking Instance-Level Spatial Memory and Reasoning in Egocentric Video Streams"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25849"
tags: ["EgoWitness", "第一视角视频", "空间记忆"]
---

# EgoWitness: Benchmarking Instance-Level Spatial Memory and Reasoning in Egocentric Video Streams

发布EgoWitness基准测试实例级空间记忆，并提出EgoClue智能体将4B控制器准确率提至72.65%。

[阅读原文](https://arxiv.org/abs/2611.25849)

## 内容

arXiv:2611.25849v1 Announce Type: new
Abstract: Recalling where and when an object was last seen and who saw it requires recognizing it across days and people. Existing long-video benchmarks focus on events, object categories, or relative locations, leaving instance-level spatial memory largely untested in multimodal models. To address this gap, we present EgoWitness, a benchmark for instance-level spatial memory and reasoning in egocentric video. Its 8,453 human-verified questions span approximately 324 hours of week-long and short-horizon recordings and test seven abilities, from recognizing an object or room to recalling who saw it and reasoning about room visits. Over one million reviewed masks of 34 registered landmarks and 21 movable-object labels are linked through room timelines. Among twelve direct vision-language models (VLMs), open-weight models reach at most 46.97% accuracy, and none exceeds 35% on identifying who saw an object last. We therefore propose EgoClue, a spatial-memory agent that retrieves candidate intervals, verifies instance identity, and computes spatial and temporal relations with five tools. Two-stage training with supervised fine-tuning (SFT) and Group Relative Policy Optimization (GRPO) raises its 4B controller from 23.64% to 72.65% accuracy on 1,320 held-out questions. Evidence-trace synthesis matches the best direct VLM at 74.85% on week-long questions and achieves 80.56% in environments excluded from training.
