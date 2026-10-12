---
title: "Agent Anomaly Detection, now in Private Preview on the Gemini Enterprise Agent Platform"
source: "Google Developers Blog"
category: "技术工程"
score: 80
published: ""
link: "https://developers.googleblog.com/agent-anomaly-detection-now-in-private-preview-on-the-gemini-enterprise-agent-platform/"
tags: ["Agent异常检测", "Gemini Enterprise", "OpenTelemetry"]
---

# Agent Anomaly Detection, now in Private Preview on the Gemini Enterprise Agent Platform

Gemini企业Agent平台私有预览Agent异常检测，基于OpenTelemetry轨迹识别逻辑异常与OWASP策略违规。

[阅读原文](https://developers.googleblog.com/agent-anomaly-detection-now-in-private-preview-on-the-gemini-enterprise-agent-platform/)

## 内容

Agent Anomaly Detection is a new, out-of-band oversight layer for the Gemini Enterprise Agent Platform that analyzes OpenTelemetry traces and tool calls to catch behavioral risks without adding runtime latency to live requests. It utilizes a multi-tiered detection pipeline—combining lightweight statistical scanning with deep LLM-based reasoning—to identify logical anomalies and policy violations grounded in the OWASP Agentic Top 10. Developers can triage these automated findings within Security Command Center or leverage the exposed API to programmatically block subsequent tool calls when an agent breaches defined risk thresholds.
