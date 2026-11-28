---
title: "How Agent Anomaly Detection scores on benchmarks we didn't write"
source: "Google Developers Blog"
category: "技术工程"
score: 76
published: ""
link: "https://developers.googleblog.com/how-agent-anomaly-detection-scores-on-benchmarks-we-didnt-write/"
tags: ["Agent异常检测", "目标劫持", "87%检出率"]
---

# How Agent Anomaly Detection scores on benchmarks we didn't write

谷歌称 Agent Anomaly Detection 在五个公开安全基准中检出 87% 的有害指令执行，且不增加运行时延迟。

[阅读原文](https://developers.googleblog.com/how-agent-anomaly-detection-scores-on-benchmarks-we-didnt-write/)

## 内容

Agent Anomaly Detection (AAD) provides asynchronous, low-latency monitoring for AI agents by analyzing OpenTelemetry traces and logs to flag goal hijacks and tool misuse. Tested across five public security benchmarks, AAD successfully caught 87% of harmful instructions carried out by agents without adding runtime latency. Developers can integrate AAD alongside semantic governance and strict tool limits as part of a defense-in-depth strategy to secure agentic applications.
