---
title: "I'm bullish on new architectures for long-running agents.\n\nBut long context needs to be practical to..."
source: "elvis(@omarsar0)"
category: "综合"
score: 82
published: "2026-11-10T21:11:09+08:00"
link: "https://x.com/omarsar0/status/2120142218316964143"
tags: ["Sugar Glider", "固定KV缓存", "百万token"]
---

# I'm bullish on new architectures for long-running agents.

But long context needs to be practical to...

KOL转述i14labs发布长上下文架构Sugar Glider，采用固定大小KV缓存，百万token时单服务器请求量最高提升32倍。

[阅读原文](https://x.com/omarsar0/status/2120142218316964143)

## 内容

I'm bullish on new architectures for long-running agents.  
  
But long context needs to be practical to serve.  
  
Sugar Glider is a new family of LLM architectures from [@i14labs](https://x.com/i14labs) built for long contexts.  
  
It keeps a fixed-size KV cache as context grows. At one million tokens, i14 reports up to 32x more requests per server than its baseline model.  
  
What does this mean in practice?  
  
Your agents could keep much longer histories without constantly trimming or summarizing them.  
  
And you can choose that memory size at deployment without retraining.

![Tom Mcleod](https://pbs.twimg.com/profile_images/2103257772691464192/KjNJm8W2_normal.jpg)

Tom Mcleod@todomcl

Frontier performance at a fraction of the compute.  
  
Today at [@i14labs](https://x.com/i14labs) we’re launching Sugar Glider, our new family of LLM architectures!  
  
Join the waitlist for early access: [i14.ai](http://i14.ai)  
  
Sugar Glider delivers a new Pareto frontier: extreme memory and compute efficiency whilst maintaining frontier performance, even for large models (tested up to ~1T params).  
  
O(1) per token inference → ✅  
  
Fixed size KV cache → ✅  
  
Frontier long-context retrieval quality → ✅  
  
1 billion token long context retrieval → ☑️\*\*  
(\*\*100% -> single needle @ 1B-token context, 90.5% multikey 1 @ 1B-token context.)  
  
How did we do it? Turns out a few decades in the trenches of human memory and language model research is a pretty handy starting point to solve the “intelligence vs efficiency vs memory” conundrum.  
  
... and just for something extra, we’ve been converting some of the most powerful and popular open-weight models to O(1) inference and fixed memory, with each conversion taking just hours :)  
  
Tune in via our waitlist for early model access [i14.ai](http://i14.ai)  
  
More results dropping soon!

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2119874117168160770/vid/avc1/1920x1080/63cPXePhu1Cn1yAs.mp4?tag=29)

[🔗 View on Twitter](https://x.com/todomcl/status/2119874917017723216/video/1)

[🔗 View Quoted Tweet](https://x.com/todomcl/status/2119874917017723216)

💬23🔄0❤️15👀1914📊17
