---
title: "Here's the prompt:\n\nI want you to use Anthropic's Claude models through my own Anthropic API account..."
source: "Lenny Rachitsky(@lennysan)"
category: "人工智能"
score: 64
published: "2026-11-17T08:54:12+08:00"
link: "https://x.com/lennysan/status/2122493471982592455"
tags: ["Claude API", "Prompt模板", "密钥管理"]
---

# Here's the prompt:

I want you to use Anthropic's Claude models through my own Anthropic API account...

博主分享一段提示词，指示Bot用自有Anthropic API密钥调用Claude并保存配置。

[阅读原文](https://x.com/lennysan/status/2122493471982592455)

## 内容

Here's the prompt:  
  
I want you to use Anthropic's Claude models through my own Anthropic API account for [task, e.g. drafting my podcast guest briefs].  
  
1. Ask me for my Anthropic API key with a secure secret field (never in chat). If my key belongs to a specific Anthropic workspace, ask for that workspace ID the same way.  
2. Store it only on your computer and never print it. Write a small helper script that calls the Anthropic Messages API ([api.anthropic.com/v1/messages](https://api.anthropic.com/v1/messages)) with the x-api-key and anthropic-version headers, plus the anthropic-workspace-id header if I gave you one.  
3. List the models my key can use (GET /v1/models) and show them to me so I can pick one.  
4. Send a short test message and confirm it works. If it fails, tell me the exact error (e.g. credit balance too low) so I can fix billing at [console.anthropic.com](http://console.anthropic.com).  
5. Once it works, update your skill and any routines so [model] writes the first draft and you review and fact-check it. Some models return a thinking block before the text, so keep only the text blocks. If a call fails, fall back to drafting yourself and tell me why.  
6. Save this setup to your memory so it sticks.

💬0🔄0❤️2👀862📊1
