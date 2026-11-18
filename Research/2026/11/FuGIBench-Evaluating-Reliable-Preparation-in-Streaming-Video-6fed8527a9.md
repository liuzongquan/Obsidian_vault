---
title: "FuGIBench: Evaluating Reliable Preparation in Streaming Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.16400"
tags: ["FuGIBench", "流式视频", "准备行为评测"]
---

# FuGIBench: Evaluating Reliable Preparation in Streaming Video

提出流式视频基准FuGIBench，含19,893段合成工具协助视频，评测等待、可逆准备与响应的决策。

[阅读原文](https://arxiv.org/abs/2611.16400)

## 内容

arXiv:2611.16400v2 Announce Type: replace
Abstract: An assistant watching a worker can prepare for an emerging need before the worker is ready to receive help. As the need evolves, the assistant must maintain preparation until a response is due, or withdraw it if the need disappears. Video anticipation and interactive response benchmarks leave this interval between early evidence and response largely unmeasured. We introduce FuGIBench (Future-Grounded Interaction), a streaming-video benchmark in which a model chooses among waiting, reversible preparation, and response given a causal video prefix and a task contract. The benchmark contains 19,893 synthetic tool-assistance videos across ten tool tasks, in handover, ordinary-activity, and cancelled-need tracks. One primary score credits sustained preparation, incorporates response-interval alignment, and penalizes activity when the reference prescribes waiting. On a frozen set of 1,000 episodes, a reference system with a longer preparation lead has poorer response alignment, while similar handover leads accompany different levels of activity during ordinary work in matched scenarios. Together with cancellation analyses, these results show why evaluating preparation requires tracking decisions as needs develop, become actionable, or disappear.
