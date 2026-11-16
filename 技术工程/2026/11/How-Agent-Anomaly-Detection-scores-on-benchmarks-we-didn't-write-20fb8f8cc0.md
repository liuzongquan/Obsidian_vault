---
title: "How Agent Anomaly Detection scores on benchmarks we didn't write"
source: "Google Developers Blog"
category: "技术工程"
score: 78
published: ""
link: "https://developers.googleblog.com/how-agent-anomaly-detection-scores-on-benchmarks-we-didnt-write/"
tags: ["Agent Anomaly Detection", "OpenTelemetry", "目标劫持"]
---

# How Agent Anomaly Detection scores on benchmarks we didn't write

Google发布Agent异常检测AAD，基于OpenTelemetry轨迹异步监测目标劫持与工具滥用，五个基准检出率87%。

[阅读原文](https://developers.googleblog.com/how-agent-anomaly-detection-scores-on-benchmarks-we-didnt-write/)

## 内容

Agent Anomaly Detection (AAD) provides asynchronous, low-latency monitoring for AI agents by analyzing OpenTelemetry traces and logs to flag goal hijacks and tool misuse. Tested across five public security benchmarks, AAD successfully caught 87% of harmful instructions carried out by agents without adding runtime latency. Developers can integrate AAD alongside semantic governance and strict tool limits as part of a defense-in-depth strategy to secure agentic applications.
