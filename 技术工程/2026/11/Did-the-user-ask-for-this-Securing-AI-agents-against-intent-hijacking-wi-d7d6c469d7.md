---
title: "Did the user ask for this? Securing AI agents against intent hijacking with Semantic governance policies"
source: "Google Developers Blog"
category: "技术工程"
score: 81
published: ""
link: "https://developers.googleblog.com/did-the-user-ask-for-this-securing-ai-agents-against-intent-hijacking-with-semantic-governance-policies/"
tags: ["Semantic governance", "意图劫持", "AgentDojo"]
---

# Did the user ask for this? Securing AI agents against intent hijacking with Semantic governance policies

Google 提出语义治理策略，在执行前校验工具调用是否符合用户意图，在 AgentDojo 基准上把攻击成功率从 48.7% 降至 0.9%。

[阅读原文](https://developers.googleblog.com/did-the-user-ask-for-this-securing-ai-agents-against-intent-hijacking-with-semantic-governance-policies/)

## 内容

Semantic governance policies protect AI agents from indirect prompt injection and intent hijacking by validating every proposed tool call against user intent and natural language constraints before execution. As demonstrated on the AgentDojo benchmark using a Gemini 2.5 Flash agent, this mechanism reduced attack success rates from 48.7% to 0.9% while maintaining high task utility. Developers can leverage these policies in preview within the Gemini platform via Agent Gateway to secure tool-use workflows.
