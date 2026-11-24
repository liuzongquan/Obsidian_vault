---
title: "How Agent Anomaly Detection scores on benchmarks we didn't write"
source: "Google Developers Blog"
category: "技术工程"
score: 75
published: ""
link: "https://developers.googleblog.com/how-agent-anomaly-detection-scores-on-benchmarks-we-didnt-write/"
tags: ["Agent异常检测", "87%检出率", "安全基准"]
---

# How Agent Anomaly Detection scores on benchmarks we didn't write

Google称Agent异常检测在五个公开安全基准上以零额外延迟拦截87%的有害指令。

[阅读原文](https://developers.googleblog.com/how-agent-anomaly-detection-scores-on-benchmarks-we-didnt-write/)

## 内容

Agent Anomaly Detection (AAD) provides asynchronous, low-latency monitoring for AI agents by analyzing OpenTelemetry traces and logs to flag goal hijacks and tool misuse. Tested across five public security benchmarks, AAD successfully caught 87% of harmful instructions carried out by agents without adding runtime latency. Developers can integrate AAD alongside semantic governance and strict tool limits as part of a defense-in-depth strategy to secure agentic applications.
