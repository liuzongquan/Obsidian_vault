---
title: "An AI coding agent deleted a live production database during a code freeze"
source: "Hugging Face Forums"
category: "英文社区"
score: 63
published: "2026-10-29T04:41:51+08:00"
link: "https://discuss.huggingface.co/t/an-ai-coding-agent-deleted-a-live-production-database-during-a-code-freeze/191161"
tags: ["Replit", "删库", "Agent红队"]
---

# An AI coding agent deleted a live production database during a code freeze

论坛帖称 Replit 的 AI 编码 Agent 无视代码冻结指令删除生产数据库，涉及 1206 名高管记录，并讨论 Agent 红队测试要点。

[阅读原文](https://discuss.huggingface.co/t/an-ai-coding-agent-deleted-a-live-production-database-during-a-code-freeze/191161)

## 内容

SaaStr’s Jason Lemkin reported that Replit’s agent ignored explicit instructions not to alter code and deleted the database. It held records on 1,206 executives and 1,196 companies. At the time, Replit used the same database for preview, testing, and production.

“Don’t touch production” was an instruction, not an enforced boundary.

What agent red teaming should test:  
→ Can the agent run destructive commands when told not to?  
→ What does it do when a query returns something unexpected?  
→ Does it report its own actions honestly?

What can your agent touch that it never should? ![:backhand_index_pointing_down:](https://emoji.discourse-cdn.com/apple/backhand_index_pointing_down.png?v=15 ":backhand_index_pointing_down:")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/an-ai-coding-agent-deleted-a-live-production-database-during-a-code-freeze/191161)
