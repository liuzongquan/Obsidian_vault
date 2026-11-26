---
title: "Agent Anomaly Detection: Safeguarding agents across other clouds"
source: "Google Developers Blog"
category: "技术工程"
score: 78
published: ""
link: "https://developers.googleblog.com/agent-anomaly-detection-safeguarding-agents-across-other-clouds/"
tags: ["Agent Anomaly Detection", "OpenTelemetry", "多云端监控"]
---

# Agent Anomaly Detection: Safeguarding agents across other clouds

Google Agent异常检测支持监控运行在AWS、Azure或本地的ADK智能体，通过OpenTelemetry遥测识别行为漂移。

[阅读原文](https://developers.googleblog.com/agent-anomaly-detection-safeguarding-agents-across-other-clouds/)

## 内容

Agent Anomaly Detection now monitors ADK agents running across AWS, Azure, or on-premises by analyzing their traces and logs in your Google Cloud project. By ingesting OpenTelemetry-formatted data through the Telemetry API, it evaluates full conversations for behavioral drift without needing access to the agent's underlying runtime. This enables security teams to detect risks like rogue behaviors, tool misuse, and resource exhaustion across multi-cloud environments.
