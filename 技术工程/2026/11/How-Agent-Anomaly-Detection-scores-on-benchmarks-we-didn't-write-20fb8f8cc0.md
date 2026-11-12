---
title: "How Agent Anomaly Detection scores on benchmarks we didn't write"
source: "Google Developers Blog"
category: "技术工程"
score: 82
published: ""
link: "https://developers.googleblog.com/how-agent-anomaly-detection-scores-on-benchmarks-we-didnt-write/"
tags: ["Agent Anomaly Detection", "OpenTelemetry", "87%拦截"]
---

# How Agent Anomaly Detection scores on benchmarks we didn't write

Google 介绍 Agent Anomaly Detection，基于 OTel 追踪监测 AI Agent，在五个公开基准上拦截 87% 有害指令且不增运行时延迟。

[阅读原文](https://developers.googleblog.com/how-agent-anomaly-detection-scores-on-benchmarks-we-didnt-write/)

## 内容

Agent Anomaly Detection (AAD) provides asynchronous, low-latency monitoring for AI agents by analyzing OpenTelemetry traces and logs to flag goal hijacks and tool misuse. Tested across five public security benchmarks, AAD successfully caught 87% of harmful instructions carried out by agents without adding runtime latency. Developers can integrate AAD alongside semantic governance and strict tool limits as part of a defense-in-depth strategy to secure agentic applications.
