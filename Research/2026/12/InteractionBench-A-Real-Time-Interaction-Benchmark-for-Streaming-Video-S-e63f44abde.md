---
title: "InteractionBench: A Real-Time Interaction Benchmark for Streaming Video Systems"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.05775"
tags: ["InteractionBench", "流式视频", "实时交互"]
---

# InteractionBench: A Real-Time Interaction Benchmark for Streaming Video Systems

发布InteractionBench实时交互基准，含1060个交互和812个视频，评估模型、记忆与响应控制器的内容、时序和静默合规。

[阅读原文](https://arxiv.org/abs/2610.05775)

## 内容

arXiv:2610.05775v2 Announce Type: replace
Abstract: A video assistant must speak when its instruction warrants a response and stay silent otherwise. We introduce a benchmark that evaluates this decision for the complete system of model, memory, and response controller. InteractionBench covers query responses, event triggers, and ongoing updates in 1,060 interactions over 812 videos, with 69 negative streams and 53 suites that pair counted events with look-alike near misses. It scores content accuracy, timing accuracy, and silence compliance on the video clock. Timely speech costs silence across systems. Polled Qwen3-VL-8B reaches 77.8 timing accuracy but 10.9 silence compliance. A native real-time interaction system reaches 29.2 silence compliance at 66.8 timing accuracy, yet emits on 89.9% of negative streams. No open-weight system clears a third of the near-miss suites. Fewer replies help only when chosen, as random deletion merely trades timing for silence. Offline scores miss these failures and mispredict online behavior. Adding restraint is costly, as the native system's controller adds little by itself and agentic systems add it only at about 30 s per poll.
