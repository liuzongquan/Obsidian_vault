---
title: "StreamDriveBench: One Event, Three Tests, One Blind Spot"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03793"
tags: ["驾驶视频", "MLLM", "基准"]
---

# StreamDriveBench: One Event, Three Tests, One Blind Spot

提出StreamDriveBench事件中心基准，联合评估驾驶视频的历史理解、预测与及时确认。

[阅读原文](https://arxiv.org/abs/2612.03793)

## 内容

arXiv:2612.03793v1 Announce Type: cross
Abstract: Reliable understanding of driving video streams requires MLLMs to interpret continuously evolving driving events, which is critical for safe driving assistance. Such understanding involves three complementary temporal perspectives: interpreting the past, recognizing the present, and anticipating the future. However, existing driving and streaming benchmarks largely evaluate these capabilities separately, leaving it unclear whether models can consistently understand, anticipate, and timely confirm the same event. To address this gap, we introduce \textbf{StreamDriveBench}, an event-centric benchmark linking three complementary tasks through shared driving-event transitions. History QA grounds current states using past observations; Prediction QA anticipates short-term future outcomes; and Event QA requires responding when a specified event first becomes observable, while remaining silent beforehand or if it never occurs. StreamDriveBench comprises 1,935 human-verified QA pairs across 815 event groups and 14 driving-event categories, drawn from 648 videos spanning 100 hours. Our extensive evaluations reveal a substantial gap between current MLLMs and human experts in driving-event understanding. Despite achieving promising performance in historical understanding and future prediction, MLLMs exhibit a critical blind spot in timely event confirmation, revealing limited proactive responsiveness in streaming scenarios. These findings highlight the importance of StreamDriveBench in advancing the study of evidence-grounded understanding and proactive responses in driving video streams.
