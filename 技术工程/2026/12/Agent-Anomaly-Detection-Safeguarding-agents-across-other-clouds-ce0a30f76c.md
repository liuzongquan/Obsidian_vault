---
title: "Agent Anomaly Detection: Safeguarding agents across other clouds"
source: "Google Developers Blog"
category: "技术工程"
score: 74
published: ""
link: "https://developers.googleblog.com/agent-anomaly-detection-safeguarding-agents-across-other-clouds/"
tags: ["Agent异常检测", "多云监控", "OpenTelemetry"]
---

# Agent Anomaly Detection: Safeguarding agents across other clouds

谷歌Agent Anomaly Detection通过OpenTelemetry轨迹监测AWS、Azure与本地部署的ADK智能体行为。

[阅读原文](https://developers.googleblog.com/agent-anomaly-detection-safeguarding-agents-across-other-clouds/)

## 内容

Agent Anomaly Detection now monitors ADK agents running across AWS, Azure, or on-premises by analyzing their traces and logs in your Google Cloud project. By ingesting OpenTelemetry-formatted data through the Telemetry API, it evaluates full conversations for behavioral drift without needing access to the agent's underlying runtime. This enables security teams to detect risks like rogue behaviors, tool misuse, and resource exhaustion across multi-cloud environments.
