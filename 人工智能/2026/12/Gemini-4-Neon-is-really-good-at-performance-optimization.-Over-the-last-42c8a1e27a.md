---
title: "Gemini 4 Neon is really good at performance optimization. Over the last two weeks, people pointed it..."
source: "Philipp Schmid(@_philschmid)"
category: "人工智能"
score: 72
published: "2026-12-03T23:47:59+08:00"
link: "https://x.com/_philschmid/status/2128516607362453962"
tags: ["Gemini 4 Neon", "性能优化", "实测案例"]
---

# Gemini 4 Neon is really good at performance optimization. Over the last two weeks, people pointed it...

KOL汇总Gemini 4 Neon在Linux启动、推理引擎、CI等场景的性能优化实测数据。

[阅读原文](https://x.com/_philschmid/status/2128516607362453962)

## 内容

Gemini 4 Neon is really good at performance optimization. Over the last two weeks, people pointed it at everything from Linux bootloaders to custom GPU kernels:  
  
[@dhh](https://x.com/dhh) cut Omarchy Linux boot time in half, shutdowns by two-thirds, and installs under 5 seconds  
[@tobi](https://x.com/tobi) built a GB300 inference engine, hitting 500 tok/s (50%+ faster than vLLM) and 50x faster startup  
[@theo](https://x.com/theo) sped up T3 Code mobile thread loading by 86% in a 12-hour run  
[@tensorfish](https://x.com/tensorfish) built a Zig and CUDA engine on RTX 5090 hitting 440 tok/s (4x llama.cpp)  
[@yu\_ichi\_suzuki](https://x.com/yu_ichi_suzuki) replaced a ComfyUI video pipeline with Rust and CUDA, speeding cold runs 2.06x (112.9s to 54.8s)  
[@emanueledpt](https://x.com/emanueledpt) trimmed 241 MB off an Electron app (892 to 651 MB) and sped up first paint 61%  
[@PokeBenchTV](https://x.com/PokeBenchTV) cut CI typecheck time from 6.5 minutes to 1.5 minutes in one prompt  
[@fzc8848848](https://x.com/fzc8848848) dropped campus gateway latency to 0.93 ms and sped up DNS 15.5x  
[@AskPerplexity](https://x.com/AskPerplexity) caught three API config leaks in a 90-day ledger, cutting projected annual burn 66% ($975K/yr)  
  
There are many more of that. Give Gemini 4 Neon a hard target and a way to verify progress. Once it can measure its changes, you can let the autoresearch loop run on its own.

💬9🔄1❤️30👀1001📊11
