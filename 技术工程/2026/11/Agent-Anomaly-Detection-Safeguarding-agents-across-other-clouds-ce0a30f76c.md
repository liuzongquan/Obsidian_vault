---
title: "Agent Anomaly Detection: Safeguarding agents across other clouds"
source: "Google Developers Blog"
category: "技术工程"
score: 75
published: ""
link: "https://developers.googleblog.com/agent-anomaly-detection-safeguarding-agents-across-other-clouds/"
tags: ["Agent异常检测", "OpenTelemetry", "多云监控"]
---

# Agent Anomaly Detection: Safeguarding agents across other clouds

谷歌 Agent Anomaly Detection 支持通过 OpenTelemetry 遥测数据监控运行在 AWS、Azure 及本地环境的 ADK 智能体行为漂移。

[阅读原文](https://developers.googleblog.com/agent-anomaly-detection-safeguarding-agents-across-other-clouds/)

## 内容

Agent Anomaly Detection now monitors ADK agents running across AWS, Azure, or on-premises by analyzing their traces and logs in your Google Cloud project. By ingesting OpenTelemetry-formatted data through the Telemetry API, it evaluates full conversations for behavioral drift without needing access to the agent's underlying runtime. This enables security teams to detect risks like rogue behaviors, tool misuse, and resource exhaustion across multi-cloud environments.
