---
title: "least clickbait slop post"
source: "Jerry Liu(@jerryjliu0)"
category: "人工智能"
score: 75
published: "2026-10-13T07:56:59+08:00"
link: "https://x.com/jerryjliu0/status/2109795496978235639"
tags: ["TencentDB Agent Memory", "SQLite", "长期记忆"]
---

# least clickbait slop post

转述腾讯开源Agent Memory框架，本地SQLite运行，省61%token且PersonaMem准确率提升。

[阅读原文](https://x.com/jerryjliu0/status/2109795496978235639)

## 内容

least clickbait slop post

![Divyanshi](https://pbs.twimg.com/profile_images/1729503195032911872/hGu7wTlq_normal.jpg)

Divyanshi@Divyyanshishrma

China has killed the entire vector database industry.  
  
They open-sourced TencentDB Agent Memory. It gives any AI agent long-term memory that runs 100% locally.  
  
No Pinecone. No cloud APIs. No repeating yourself every session.  
  
- 61% fewer tokens  
- PersonaMem accuracy: 48% → 76%  
- Zero external API dependencies  
- Runs on plain SQLite  
  
Most memory systems compress your history into an opaque vector pile. when recall goes wrong, you're guessing. this one doesn't compress, it builds a semantic pyramid.  
  
L0 Conversation → L1 Atom → L2 Scenario → L3 Persona.  
  
Short-term state gets encoded as a Mermaid graph in your agent's context. verbose tool logs get offloaded to disk. when the agent needs proof, it drills back via node\_id to the exact raw log.  
  
no lossy compression. every layer is readable markdown you can just open and inspect.  
  
5.1k stars. 100% Open Source.

![Tweet Image](https://pbs.twimg.com/media/HUbgi59bkAEQnA5.jpg)

[🔗 View Quoted Tweet](https://x.com/Divyyanshishrma/status/2109620371628622158)

💬0🔄0❤️2👀365📊1
