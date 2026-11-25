---
title: "Visual-State Graph Memory for Streaming Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32369"
tags: ["Visual-State Graph", "流式视频", "图记忆"]
---

# Visual-State Graph Memory for Streaming Video Understanding

提出免训练视觉状态图记忆VSG，用对象关系图与事件日志替代原始帧，改善流式视频历史推理。

[阅读原文](https://arxiv.org/abs/2611.32369)

## 内容

arXiv:2611.32369v1 Announce Type: new
Abstract: In streaming video understanding, the evidence needed to answer a question may have already left the recent-frame window. Keeping all frames does not scale with video length, while dropping older frames limits the model's ability to reason about the past. We propose Visual-State Graph (VSG), a training-free memory that stores the state of a stream rather than the raw sequence of frames. VSG represents the stream as a graph of objects and their relations, together with a log of events; similar to a dynamically evolving scene graph. An object observed repeatedly is represented by one persistent node, with a timestamped history of how its state changes. To determine whether a newly mentioned object already exists in the graph, we compare the relations it takes part in with those of stored objects. We build this memory as the video arrives, before the questions are known. When a question arrives, we retrieve relevant objects and events alongside recent frames under a fixed input budget. Our evaluation spans four streaming-video benchmarks and seven open-source vision-language models ranging from 7B to 32B parameters. Under matched input budgets, VSG improves reasoning about the past while preserving real-time understanding.
