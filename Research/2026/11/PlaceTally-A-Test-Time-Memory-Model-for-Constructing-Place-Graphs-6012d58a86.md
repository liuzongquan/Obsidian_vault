---
title: "PlaceTally: A Test-Time Memory Model for Constructing Place Graphs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22608"
tags: ["PlaceTally", "视频计数", "地点图"]
---

# PlaceTally: A Test-Time Memory Model for Constructing Place Graphs

提出问题无关的测试时记忆模型构建地点图，每个地点最多用128帧计数，重访场景下相对准确率显著优于整段读视频。

[阅读原文](https://arxiv.org/abs/2611.22608)

## 内容

arXiv:2611.22608v1 Announce Type: new
Abstract: Counting distinct objects in a video is hard when the camera returns to places it has seen. A vision-language model that reads the whole video answers with a few small numbers, and one that reads it in parts counts an object again in every part that shows it. Object trackers need the category before the video is read, or a fixed vocabulary. We observe that a memory for counting does not need to know what it is looking for, only where it has been: objects rarely leave a room between visits, so parts of a video grouped by place share almost no objects, and a place can be recognised before any question is asked. Building on this, we introduce PlaceTally, a question-blind test-time memory model that constructs a place graph for each video. Each video fragment joins the place of its best earlier match or opens a new place, because a strong match is rarely wrong while a true return often matches weakly. A frozen vision-language model counts each place once from at most 128 of its frames, so every read has a bounded input and the memory grows with the number of places; the graph is built 15 times faster than real time. On RevisitCount, our benchmark of real room re-recordings, it scores 62.5% mean relative accuracy on test rooms and 61.2% on held-out rooms, against 51.2% and 44.3% for the same model reading the whole video. It stays level as rooms return more or less often, while a fixed correction of summed visits moves from 38.5% to 61.4%.
