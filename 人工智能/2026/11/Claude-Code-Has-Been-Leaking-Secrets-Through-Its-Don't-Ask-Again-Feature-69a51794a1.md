---
title: "Claude Code Has Been Leaking Secrets Through Its \"Don't Ask Again\" Feature"
source: "InfoQ"
category: "人工智能"
score: 72
published: "2026-11-22T19:00:00+08:00"
link: "https://www.infoq.com/news/2026/11/claude-code-leaking-secrets/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["Claude Code", "密钥泄露", "Don't Ask Again"]
---

# Claude Code Has Been Leaking Secrets Through Its "Don't Ask Again" Feature

Apiiro发现Claude Code的“Don't Ask Again”机制会在本地配置和git历史中暴露密钥，共检出2,282处。

[阅读原文](https://www.infoq.com/news/2026/11/claude-code-leaking-secrets/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/11/claude-code-leaking-secrets/en/headerimage/linux-6-12-real-time-1795344939763.jpeg)

Agentic security firm Apiiro found that Claude Code has been exposing secrets in public repositories due to how it stores them in local file on developers' machines to implement "Don't Ask Again". The company identified 1,122 secrets in claude/settings.local.json files and another 1,160 in git history, in the shared settings.json, and in agent chat transcripts stored in repos.

*By Sergio De Simone*
