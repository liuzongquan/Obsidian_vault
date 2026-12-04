---
title: "Check what your AI agents do before they do it, with Semantic governance policies"
source: "Google Developers Blog"
category: "技术工程"
score: 77
published: ""
link: "https://developers.googleblog.com/check-what-your-ai-agents-do-before-they-do-it-with-semantic-governance-policies/"
tags: ["语义治理策略", "Agent Gateway", "提示注入"]
---

# Check what your AI agents do before they do it, with Semantic governance policies

Google 推出语义治理策略，在执行前内联校验 Agent 的每次工具调用，防越权共享与提示注入。

[阅读原文](https://developers.googleblog.com/check-what-your-ai-agents-do-before-they-do-it-with-semantic-governance-policies/)

## 内容

Semantic governance policies enable developers to govern AI agents by evaluating every proposed tool call inline before execution. Operating via Agent Gateway, the policy engine checks each action against user intent and plain-language rules to prevent unauthorized data sharing and prompt injection attacks. Developers can easily attach natural-language constraints to their agents and monitor auditable verdicts through Cloud Logging.
