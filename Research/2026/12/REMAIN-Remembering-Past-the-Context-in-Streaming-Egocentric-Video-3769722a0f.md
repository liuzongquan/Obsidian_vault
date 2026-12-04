---
title: "REMAIN: Remembering Past the Context in Streaming Egocentric Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05562"
tags: ["REMAIN", "流式自我中心视频", "无字幕记忆"]
---

# REMAIN: Remembering Past the Context in Streaming Egocentric Video

提出REMAIN用语音与帧两路索引的无字幕长期记忆配合局部流式窗口，证据超出窗口时精度提升9.1与7.2点，写记忆GPU时间较逐段生成字幕少84-94%。

[阅读原文](https://arxiv.org/abs/2612.05562)

## 内容

arXiv:2612.05562v1 Announce Type: cross
Abstract: Streaming video understanding faces a fundamental trade-off between memory efficiency and long-horizon retention. Existing streaming models discard or compress distant history, losing context from hours earlier, whereas long-video memory systems preserve it by captioning every clip with a generative model regardless of query demand. We introduce REMAIN, which pairs a local streaming window with a caption-free long-term memory. Instead of captions, REMAIN indexes past clips by two complementary keys, speech and frames, and reads the retrieved clips with the current window in one model call. By bypassing dense captioning during ingestion, REMAIN writes memory continuously at low cost while remaining ready to answer a query at any moment. On TeleEgo's multi-hour egocentric streams, REMAIN preserves accuracy on queries whose evidence lies within the window, and improves accuracy by 9.1 points once the evidence falls outside it. On EgoLifeQA's week-long stream, with every setting carried over from TeleEgo, it improves accuracy over the window alone by 7.2 points. With speech recognition as a front end shared by every method, writing the memory takes 84 to 94% less GPU time than captioning every clip. These findings demonstrate that, given transcribed speech, multi-hour egocentric streams can be indexed cheaply and interpreted strictly on demand. Code and the evaluation protocol will be released.
