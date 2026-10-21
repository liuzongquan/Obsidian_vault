---
title: "Step by Step guide: Build a Voice Agent That Never Goes Silent using ADK"
source: "Google Developers Blog"
category: "技术工程"
score: 72
published: ""
link: "https://developers.googleblog.com/step-by-step-guide-build-a-voice-agent-that-never-goes-silent-using-adk/"
tags: ["Agent Development Kit", "gemini-3.8-live", "语音Agent"]
---

# Step by Step guide: Build a Voice Agent That Never Goes Silent using ADK

Google 发布教程，用开源 ADK 与 gemini-3.8-live 结合流式工具与响应调度，构建长任务下不沉默的语音 Agent。

[阅读原文](https://developers.googleblog.com/step-by-step-guide-build-a-voice-agent-that-never-goes-silent-using-adk/)

## 内容

The open-source Agent Development Kit (ADK) and gemini-3.8-live enable developers to build responsive voice agents by implementing non-blocking tools in Python. Developers can use streaming tools to yield progress updates or background execution patterns to keep conversations fluid during long-running backend queries. Additionally, configuring response scheduling behaviors such as WHEN\_IDLE, INTERRUPT, or SILENT gives developers precise control over when and how tool results are delivered into the conversation.
