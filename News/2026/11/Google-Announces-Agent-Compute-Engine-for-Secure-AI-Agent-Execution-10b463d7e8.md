---
title: "Google Announces Agent Compute Engine for Secure AI Agent Execution"
source: "Infoq"
category: "News"
score: 83
published: "2026-11-22T14:30:00+08:00"
link: "https://www.infoq.com/news/2026/11/google-agent-compute-engine/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["Agent Compute Engine", "微VM隔离", "Agent Gateway"]
---

# Google Announces Agent Compute Engine for Secure AI Agent Execution

谷歌发布Agent Compute Engine，在隔离微VM中运行AI Agent，支持断点恢复，并由网关注入密钥。

[阅读原文](https://www.infoq.com/news/2026/11/google-agent-compute-engine/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/11/google-agent-compute-engine/en/headerimage/generatedHeaderImage-1793561615054.jpg)

Google recently announced Agent Compute Engine, a managed service that runs AI agents in isolated microVMs, with checkpointing capabilities to suspend and resume execution environments. The design keeps credentials, API keys, and OAuth refresh tokens outside the agent sandbox, using an external Agent Gateway to authenticate requests and inject the required secrets.

*By Renato Losio*
