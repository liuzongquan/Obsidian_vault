---
title: "Great initial results Benjamin! https://t.co/Zfj8ti09L7"
source: "NVIDIA AI(@NVIDIAAI)"
category: "人工智能"
score: 72
published: "2026-12-05T08:27:10+08:00"
link: "https://x.com/NVIDIAAI/status/2129009650142224628"
tags: ["SGLang", "NIM", "KV缓存"]
---

# Great initial results Benjamin! https://t.co/Zfj8ti09L7

NVIDIA 转发第三方测试：NIM 中 Gemma 4 31B NVFP4 经默认 KV 缓存调优后 8 并发吞吐提升 31%。

[阅读原文](https://x.com/NVIDIAAI/status/2129009650142224628)

## 内容

Great initial results Benjamin! [x.com/bnjmn\_marie/st…](https://x.com/bnjmn_marie/status/2120905710150074583)

![Benjamin Marie](https://pbs.twimg.com/profile_images/1159727932178255872/KsB_2Khx_normal.jpg)

Benjamin Marie@bnjmn\_marie

I'm testing SGLang through NIM. I want to see whether NVIDIA's container really gets good inference speed without tuning anything myself, since I don't know much SGLang.  
  
First test is promising: Gemma 4 31B NVFP4 on one RTX PRO 6000, NIM 2.1.5 vs. plain SGLang 0.5.21 (the same build NIM ships).  
  
- 1 request: same speed (35 tok/s)  
- KV cache: 123K → 160K tokens  
- 128K-token prompts: rejected → served  
- 8 concurrent requests: 118 → 154 tok/s (+31%)  
  
I was quite surprised by the speedup... but it's just thanks to a better default KV cache setting. NIM gives SGLang more GPU memory for the KV cache (mem-fraction-static 0.92). SGLang's own heuristic picks 0.785 and leaves ~17 GB of VRAM unused.  
  
Beyond that, NIM is mostly convenience: one container, it picks the parallelism for your GPUs, and it has health endpoints if you run it on Kubernetes.  
  
Next test with hardware configurations for which NIM is actually tuned: 8x B200 or 8x H200.

![Tweet Image](https://pbs.twimg.com/media/HW52iwWakAAyYlK.jpg)

[🔗 View Quoted Tweet](https://x.com/bnjmn_marie/status/2120905710150074583)

💬0🔄0❤️4👀918📊1
