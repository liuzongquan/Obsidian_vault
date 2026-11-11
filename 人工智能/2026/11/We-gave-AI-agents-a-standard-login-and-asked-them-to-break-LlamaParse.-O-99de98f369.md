---
title: "We gave AI agents a standard login and asked them to break LlamaParse.\n\nOver four days, they tested ..."
source: "LlamaIndex 🦙(@llama_index)"
category: "人工智能"
score: 76
published: "2026-11-12T01:52:49+08:00"
link: "https://x.com/llama_index/status/2120575489752568097"
tags: ["LlamaParse", "Agent红队测试", "MCP服务器"]
---

# We gave AI agents a standard login and asked them to break LlamaParse.

Over four days, they tested ...

LlamaIndex给AI Agent标准登录权限红队测试LlamaParse四天，总结模型行为波动与隐蔽文本提取等发现。

[阅读原文](https://x.com/llama_index/status/2120575489752568097)

## 内容

We gave AI agents a standard login and asked them to break LlamaParse.  
  
Over four days, they tested every step a document goes through: parsing, extraction, indexing, deployed agents and our MCP server.  
  
What we learned:  
1/ Model behavior varies between runs, so a single test pass is not enough  
2/ Some vulnerabilities only appear once you build a real application  
3/ Defining expected behavior up front separates real issues from noise  
4/ Extraction reads everything on the page, including text a person can’t see  
  
Our engineering team wrote up the full breakdown below.

![Tweet Image](https://pbs.twimg.com/media/HW3MKXQawAACnaK.jpg)

💬5🔄1❤️7👀673📊5
