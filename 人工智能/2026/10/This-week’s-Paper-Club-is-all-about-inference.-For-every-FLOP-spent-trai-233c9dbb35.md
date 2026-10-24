---
title: "This week’s Paper Club is all about inference. \n\nFor every FLOP spent training a model, roughly six ..."
source: "Y Combinator(@ycombinator)"
category: "人工智能"
score: 78
published: "2026-10-25T00:30:36+08:00"
link: "https://x.com/ycombinator/status/2114031815916912736"
tags: ["推理栈", "SGLang", "KV缓存"]
---

# This week’s Paper Club is all about inference. 

For every FLOP spent training a model, roughly six ...

YC Paper Club专题讨论推理栈：训练每1 FLOP对应约6 FLOP推理开销，覆盖路由、缓存、调度与内核。

[阅读原文](https://x.com/ycombinator/status/2114031815916912736)

## 内容

This week’s Paper Club is all about inference.   
  
For every FLOP spent training a model, roughly six go to serving it each year — and getting that part right has produced over $220 billion in market cap in the last decade.  
  
But inference is much more than calling model.forward. Every token has to move through a complicated stack of routing, caching, scheduling, kernels, memory, and hardware, all while balancing speed, cost, and quality.  
  
We brought together researchers and builders from [@togethercompute](https://x.com/togethercompute), [@ollama](https://x.com/ollama), [@luminal\_ai](https://x.com/luminal_ai), and [@sgl\_project](https://x.com/sgl_project) & [@radixark](https://x.com/radixark) to take us through that stack from end to end. We’ll see how a token gets from an API request to a GPU and back, why the same open model can perform differently depending on who serves it, and how new approaches to compilers and caching are making inference faster and more efficient.  
  
00:00 - Why inference matters more than training  
08:24 - Three kinds of inference innovation  
12:14 - Dan Fu ([@realDanFu](https://x.com/realDanFu)): the lifecycle of an inference request  
42:18 - Jeff Morgan ([@jmorgan](https://x.com/jmorgan)): not all open model tokens are the same  
1:04:31 - Joe Fioti ([@joefioti](https://x.com/joefioti)): compiling models with search, not heuristics  
1:30:30 - Liangsheng Yin ([@lsyincs](https://x.com/lsyincs)): SGLang and memory for the agent era

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2113897257254961152/vid/avc1/3840x2160/mEP_uK454mcpaHmO.mp4?tag=29)

[🔗 View on Twitter](https://x.com/ycombinator/status/2114031815916912736/video/1)

💬20🔄15❤️69👀11333📊30
