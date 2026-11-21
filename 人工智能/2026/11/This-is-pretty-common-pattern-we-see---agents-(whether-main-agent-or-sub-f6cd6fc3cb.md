---
title: "This is pretty common pattern we see - agents (whether main agent or subagents) can’t reliably edit ..."
source: "Harrison Chase(@hwchase17)"
category: "人工智能"
score: 78
published: "2026-11-22T01:11:27+08:00"
link: "https://x.com/hwchase17/status/2124188957001023548"
tags: ["Curator代理", "子代理", "wiki编辑"]
---

# This is pretty common pattern we see - agents (whether main agent or subagents) can’t reliably edit ...

LangChain的Harrison Chase指出子代理不可靠编辑知识库，建议由独立curator代理统一修改。

[阅读原文](https://x.com/hwchase17/status/2124188957001023548)

## 内容

This is pretty common pattern we see - agents (whether main agent or subagents) can’t reliably edit the wiki, so you want a separate agent to do all the edits (what I call a curator agent here)

![hims](https://pbs.twimg.com/profile_images/1924099686123597825/gJe2i2Jf_normal.jpg)

hims@himanshutwtxs

really like the overall idea, a banger again :)  
  
been doing something similar in practice myself. one thing that helped a lot was not letting subagents touch the skills or knowledge at all  
  
when each of them edited it, it turned into a mess pretty fast. so now subagents just report back to the orchestrator, and based on what worked and what failed, only the orch makes the changes

[🔗 View Quoted Tweet](https://x.com/himanshutwtxs/status/2124187585627177450)

💬8🔄2❤️12👀1445📊7
