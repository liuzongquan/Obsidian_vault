---
title: "OCRia-1 is one of the fastest models ever for doc parsing. We sped up OCRia-1 by 10x on a single B20..."
source: "Jerry Liu(@jerryjliu0)"
category: "综合"
score: 82
published: "2026-11-04T03:16:26+08:00"
link: "https://x.com/jerryjliu0/status/2117697428833132986"
tags: ["OCRia-1", "10倍加速", "B200"]
---

# OCRia-1 is one of the fastest models ever for doc parsing. We sped up OCRia-1 by 10x on a single B20...

LlamaIndex称OCRia-1单张B200上从285 tok/s提速到2800 tok/s，靠量化、投机解码等18项优化。

[阅读原文](https://x.com/jerryjliu0/status/2117697428833132986)

## 内容

OCRia-1 is one of the fastest models ever for doc parsing. We sped up OCRia-1 by 10x on a single B200 (285 tok/s --> 2800 tok/s).   
  
there are a ton of useful learnings in this extremely detailed blog post for anyone looking to optimize models!  
  
\* we made use of established practices, like quantization and spec decoding (dflash2), to simultaneously reduce memory usage and increase tokens per second  
\* we made 17 other optimizations - replaySSM, kernel fusion, vLLM changes, and more.  
  
Huge shoutout to our research team. They've made it possible for us to serve billions of pages at scale. We've continuing to make massive improvements to bring down latency across the board in LlamaParse.   
  
Check it out: [llamaindex.ai/blog/the-infer…](https://www.llamaindex.ai/blog/the-inference-stack-behind-ocria)

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2117697295097708544/vid/avc1/1280x720/97I8iUDKzUb7v9uF.mp4?tag=29)

[🔗 View on Twitter](https://x.com/jerryjliu0/status/2117697428833132986/video/1)

![LlamaIndex 🦙](https://pbs.twimg.com/profile_images/1967920417760251904/0ytfduMQ_normal.png)

LlamaIndex 🦙@llama\_index

We got OCRia-1 generating tokens nearly 10× faster on a single B200.  
  
Getting there meant making much better use of the same GPU. We tuned how OCRia-1 runs for the demands of document parsing, testing every change for both speed and accuracy.  
  
Some improvements were only 2–5%. Seventeen smaller optimizations later, “just a few percent” starts adding up.  
  
Our infrastructure team wrote up what worked, how they tested the changes, and what they learned about making document models run faster.  
  
We also plan to contribute some of these optimizations back to the open-source vLLM project. Read the full breakdown →  
[llamaindex.ai/blog/the-infer…](https://www.llamaindex.ai/blog/the-inference-stack-behind-ocria)  
  
Watch the video below to see OCRia-1’s token generation before and after the optimizations.

[Your browser does not support the video tag.](https://video.twimg.com/ext_tw_video/2117660335075155968/pu/vid/avc1/1280x720/8ko6LB0MLiOmkKSA.mp4?tag=12)

[🔗 View on Twitter](https://x.com/llama_index/status/2117660347087626402/video/1)

[🔗 View Quoted Tweet](https://x.com/llama_index/status/2117660347087626402)

💬17🔄4❤️37👀3381📊21
