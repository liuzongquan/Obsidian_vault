---
title: "AI Search reads each trajectory within a fixed token budget.\n\nMost questions about behavior only nee..."
source: "LangChain(@LangChainAI)"
category: "人工智能"
score: 74
published: "2026-10-17T01:00:00+08:00"
link: "https://x.com/LangChain/status/2111140114131046507"
tags: ["Open SWE", "token预算", "轨迹分析"]
---

# AI Search reads each trajectory within a fixed token budget.

Most questions about behavior only nee...

LangChain统计Open SWE的150段对话轨迹，中位84K token，约四分之三为工具输出。

[阅读原文](https://x.com/LangChain/status/2111140114131046507)

## 内容

AI Search reads each trajectory within a fixed token budget.  
  
Most questions about behavior only need a small slice, and we checked that on 150 conversations from Open SWE, the coding agent our team uses every day.  
  
✅ The median ran 84K tokens  
✅ About 1.5K of that was the user’s messages and the agent’s final reply  
✅ Roughly 3/4 was tool output: file reads, shell commands, test logs   
  
[langchain.com/blog/agent-tra…](https://www.langchain.com/blog/agent-traces-ai-search-langsmith)

💬0🔄1❤️2👀319📊1
