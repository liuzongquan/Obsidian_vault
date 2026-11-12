---
title: "Super interesting work on agent memory.\n\n(this is a must-read)\n\nIt discusses whether agents can mana..."
source: "elvis(@omarsar0)"
category: "综合"
score: 82
published: "2026-11-12T22:37:02+08:00"
link: "https://x.com/omarsar0/status/2120888604402815485"
tags: ["SoMem", "Agent记忆", "LoCoMo"]
---

# Super interesting work on agent memory.

(this is a must-read)

It discusses whether agents can mana...

推文介绍SoMem让Agent用链接文档自组织记忆，在LoCoMo等基准领先。

[阅读原文](https://x.com/omarsar0/status/2120888604402815485)

## 内容

Super interesting work on agent memory.  
  
(this is a must-read)  
  
It discusses whether agents can manage their own memory. If so, what would that self-organized memory look like?  
  
This is the closest implementation that I have seen to my own memory system. I mostly use linked documents with my agents, and it has been working extremely well. It works well because frontier models have gotten better at persisting external knowledge.  
  
The problem:  
  
Memory systems usually fix the schema in advance, with set record types and rules for how to group them.  
  
The solution:  
  
SoMem gives the agent ordinary linked documents instead. The agent decides what to summarize, which topics to create, and when to revise them.  
  
Every summary links back to the original interaction as evidence, and the runtime builds time, relation, and recency views on top.  
  
At question time, the agent chooses what to search and follows links to the source when it needs to check.  
  
SoMem beat the strongest baseline by 2.66 points on LoCoMo, 3.10 on BEAM-100K, and 2.00 on LongMemEval-S. Memory built by one model also worked when read by another.  
  
If your agent already reads and writes files, try letting it organize memory as linked notes before adding a vector store.  
  
[arxiv.org/abs/2611.11929](https://arxiv.org/abs/2611.11929)  
  
Chat with Paper: [academy.dair.ai/papers/can-llm…](https://academy.dair.ai/papers/can-llm-agents-organize-their-own-memory-2611.11929)

![Tweet Image](https://pbs.twimg.com/media/HW7o8gtbcAATS40.jpg)

💬20🔄6❤️46👀3870📊31
