---
title: "SnapRecall: Real-Time Video Understanding with Cumulative Memory Routing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02857"
tags: ["SnapRecall", "流式视频理解", "记忆快照"]
---

# SnapRecall: Real-Time Video Understanding with Cumulative Memory Routing

论文提出流式视频语言模型SnapRecall，用局部注意力保留近期细节并把被逐出token累积为有界记忆快照，以更小token预算在OVO-Bench追平或领先。

[阅读原文](https://arxiv.org/abs/2612.02857)

## 内容

arXiv:2612.02857v1 Announce Type: new
Abstract: Real-time video assistants must understand ongoing events while recalling distant history under a fixed memory budget. Existing approaches retain or prune historical tokens, or compress them into a single evolving state, limiting either storage efficiency or selective access to past states. We present SnapRecall, a streaming VLM that preserves recent visual details through local attention and accumulates evicted tokens into a bounded bank of compact memory snapshots, each summarizing the stream up to its corresponding time. Each incoming token selectively reads these snapshots, and a learned gate fuses the resulting historical context with local attention. We further introduce a compact axis-aligned variant to reduce memory storage. SnapRecall matches or exceeds leading streaming VLMs in real-time perception and historical recall in OVO-Bench, using a smaller token budget, fewer training instructions, and substantially lower peak memory that remains constant over long streams. It also achieves strong results on StreamingBench, ProactiveVideoQA, and SPOT-Bench with promising proactive capabilities. All resources will be released on our project page.
