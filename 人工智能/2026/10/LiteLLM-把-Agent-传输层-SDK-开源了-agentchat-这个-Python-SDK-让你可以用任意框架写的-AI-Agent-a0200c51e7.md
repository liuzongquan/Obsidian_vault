---
title: "LiteLLM 把 Agent 传输层 SDK 开源了\n\nagentchat 这个 Python SDK 让你可以用任意框架写的 AI Agent 统一接入 Slack、Teams、iMessage、..."
source: "meng shao(@shao__meng)"
category: "人工智能"
score: 82
published: "2026-10-13T09:31:07+08:00"
link: "https://x.com/shao__meng/status/2109819186893766721"
tags: ["LiteLLM", "agentchat", "Agent 传输层"]
---

# LiteLLM 把 Agent 传输层 SDK 开源了

agentchat 这个 Python SDK 让你可以用任意框架写的 AI Agent 统一接入 Slack、Teams、iMessage、...

LiteLLM 开源 agentchat SDK，可将任意框架的 Agent 统一接入 Slack、Teams、iMessage 等五个聊天平台。

[阅读原文](https://x.com/shao__meng/status/2109819186893766721)

## 内容

LiteLLM 把 Agent 传输层 SDK 开源了  
  
agentchat 这个 Python SDK 让你可以用任意框架写的 AI Agent 统一接入 Slack、Teams、iMessage、WhatsApp、Discord 五个聊天平台。避免自己处理一遍 OAuth、webhook 签名、Socket 连接、去重、会话隔离这种接入工作。  
  
架构：管道 + 协议 + 值对象  
平台事件 → Channel 适配器（解码/路由）→ AgentChat 核心（去重→加会话锁→入历史→分发）  
→ 应用 handler（授权、调用你的 agent）→ 回复原路送达  
  
开源地址：[github.com/BerriAI/agentc…](https://github.com/BerriAI/agentchat)

![Tweet Image](https://pbs.twimg.com/media/HUeVW6ZbcAA9a-r.jpg)

![Ishaan](https://pbs.twimg.com/profile_images/1613813310264340481/lz54oEiB_normal.jpg)

Ishaan@ishaan\_jaff

We're open sourcing agentchat, it's a unified SDK that allows you to connect your agent to Slack, Teams, iMessage, email, and WhatsApp in 2 lines of code and works with any agent SDK  
  
We noticed we kept on rebuilding the stack to connect our agents to different channels and ended up building the same shared layer. That's where agentchat came in.  
  
This allows you as a developer to focus on your core agent's brain and let the SDK manage your connections with different channels.

![Tweet Image](https://pbs.twimg.com/media/HUdYeivWEAANjcm.jpg)

[🔗 View Quoted Tweet](https://x.com/ishaan_jaff/status/2109752409597845962)

💬3🔄1❤️4👀410📊3
