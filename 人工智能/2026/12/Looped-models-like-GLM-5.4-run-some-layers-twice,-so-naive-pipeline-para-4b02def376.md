---
title: "Looped models like GLM-5.4 run some layers twice, so naive pipeline parallelism slows agents with lo..."
source: "Fireworks AI(@FireworksAI_HQ)"
category: "人工智能"
score: 80
published: "2026-12-05T02:20:51+08:00"
link: "https://x.com/FireworksAI_HQ/status/2128917466021851483"
tags: ["GLM-5.4", "流水线并行", "长提示词"]
---

# Looped models like GLM-5.4 run some layers twice, so naive pipeline parallelism slows agents with lo...

Fireworks AI说明GLM-5.4等循环层模型在朴素流水线并行下会拖慢长提示词Agent，采用乒乓布局交错两个128K提示词后耗时从11.8秒降至8.5秒。

[阅读原文](https://x.com/FireworksAI_HQ/status/2128917466021851483)

## 内容

Looped models like GLM-5.4 run some layers twice, so naive pipeline parallelism slows agents with long prompts.   
  
On a ping-pong layout, interleaving two 128K-token prompts finishes both in 8.5 s instead of 11.8 s.   
  
A comparison of two layouts: [bit.ly/parallelismx](https://bit.ly/parallelismx)

[![Animated GIF](https://pbs.twimg.com/tweet_video_thumb/HYtvHuDbMAAmreO.jpg)](https://video.twimg.com/tweet_video/HYtvHuDbMAAmreO.mp4)

💬2🔄4❤️25👀1140📊7
