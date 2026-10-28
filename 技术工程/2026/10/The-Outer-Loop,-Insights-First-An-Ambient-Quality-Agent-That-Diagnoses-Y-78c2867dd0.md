---
title: "The Outer Loop, Insights First: An Ambient Quality Agent That Diagnoses Your Production Agent"
source: "Google Developers Blog"
category: "技术工程"
score: 73
published: ""
link: "https://developers.googleblog.com/the-outer-loop-insights-first-an-ambient-quality-agent-that-diagnoses-your-production-agent/"
tags: ["AQuA", "Agent诊断", "开源"]
---

# The Outer Loop, Insights First: An Ambient Quality Agent That Diagnoses Your Production Agent

Google 开源环境质量 Agent AQuA，在生产 Agent 旁监测失败簇并定位根因到部署源码快照。

[阅读原文](https://developers.googleblog.com/the-outer-loop-insights-first-an-ambient-quality-agent-that-diagnoses-your-production-agent/)

## 内容

How do you keep improving an AI agent after the first 80%, once it serves real production traffic and silent quality regressions return HTTP 200 OK? We are open-sourcing AQuA (Ambient Quality Agent), a reference implementation that runs beside your production agent in Google Cloud, sweeps and verifies failure clusters against conversation transcripts, and diagnoses root causes anchored to the exact deployed source snapshot.
