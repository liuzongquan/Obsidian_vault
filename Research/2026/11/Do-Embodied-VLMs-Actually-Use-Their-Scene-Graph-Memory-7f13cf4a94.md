---
title: "Do Embodied VLMs Actually Use Their Scene-Graph Memory?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02056"
tags: ["场景图记忆", "具身VLM", "图交换测试"]
---

# Do Embodied VLMs Actually Use Their Scene-Graph Memory?

提出图交换测试诊断具身VLM是否使用场景图记忆，发现文本输入强、图编码器信息被池化丢弃。

[阅读原文](https://arxiv.org/abs/2611.02056)

## 内容

arXiv:2611.02056v1 Announce Type: cross
Abstract: Embodied agents that answer questions about their route need a memory of what they saw, and scene graphs are a natural form for it. A vision-language model (VLM) can receive such a graph as text or through a graph encoder, but accuracy alone cannot show whether the graph holds the episode's facts, reaches the model, or is actually relied on. In this diagnostic study, we introduce a graph-swap test for the last of these: each episode is given another episode's graph, and we count how many answers change. On an embodied question-answering benchmark with routes through two to seven rooms, we use it to compare ways of delivering scene-graph memory to a fine-tuned VLM. As text, the memory is used strongly, adding 30 points on route questions. As a graph, it is not, and we trace why: the encoder preserves the information, but standard pooled and late fusion discard it. Giving each node its own input token recovers part of it, a gain of 8.3 points on route questions that the swap test confirms comes from the graph. The test also exposes a shortcut that accuracy hides: when the same facts appear in the text, the model ignores its graph. The test thus offers a cheap check of whether a VLM uses its scene-graph memory, and our analysis points to how that memory should be delivered.
