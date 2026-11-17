---
title: "KV-cache compatible decision-model based routing on Perplexity Orchestrator API"
source: "Aravind Srinivas(@AravSrinivas)"
category: "综合"
score: 85
published: "2026-11-18T05:05:59+08:00"
link: "https://x.com/AravSrinivas/status/2122798425842536740"
tags: ["Perplexity", "Orchestrator API", "KV缓存路由"]
---

# KV-cache compatible decision-model based routing on Perplexity Orchestrator API

Perplexity发布Orchestrator API，聚合45+开源与商用模型，支持KV缓存友好的决策模型路由与自动故障切换，可按任务指定模型。

[阅读原文](https://x.com/AravSrinivas/status/2122798425842536740)

## 内容

KV-cache compatible decision-model based routing on Perplexity Orchestrator API

![Denis Yarats](https://pbs.twimg.com/profile_images/2092481281749884928/cKooolWU_normal.jpg)

Denis Yarats@denisyarats

we are launching the Orchestrator API: 45+ open-weight and proprietary models in one api, with automatic provider failover and unified billing.  
  
general model routing doesn't really work in practice: it breaks the kv cache and is usually overfit to a few benchmarks. so we designed our routing api differently: it's kv cache friendly, and you decide which models to use for which tasks.  
  
one example: fable 5.2 often refuses benign security and biology tasks, so we route those (and anything after a refusal) to gpt-6.1 sol. on terminal-bench 4.1 this goes from 38 to 41 solved tasks out of 63.

[![Animated GIF](https://pbs.twimg.com/tweet_video_thumb/HXWoEgCXgAEDfbM.jpg)](https://video.twimg.com/tweet_video/HXWoEgCXgAEDfbM.mp4)

[🔗 View Quoted Tweet](https://x.com/denisyarats/status/2122787728672645610)

💬6🔄0❤️17👀3573📊5
