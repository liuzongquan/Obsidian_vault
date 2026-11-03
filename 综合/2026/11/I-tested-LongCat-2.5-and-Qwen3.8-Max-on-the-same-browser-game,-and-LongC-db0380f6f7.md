---
title: "I tested LongCat-2.5 and Qwen3.8-Max on the same browser game, and LongCat got it done for $0.28 ver..."
source: "elvis(@omarsar0)"
category: "综合"
score: 78
published: "2026-11-03T22:30:45+08:00"
link: "https://x.com/omarsar0/status/2117625533794332885"
tags: ["LongCat-2.5", "Qwen3.8-Max", "成本对比"]
---

# I tested LongCat-2.5 and Qwen3.8-Max on the same browser game, and LongCat got it done for $0.28 ver...

开发者实测LongCat-2.5与Qwen3.8-Max构建同款浏览器游戏，前者成本0.28美元、耗时34分钟。

[阅读原文](https://x.com/omarsar0/status/2117625533794332885)

## 内容

I tested LongCat-2.5 and Qwen3.8-Max on the same browser game, and LongCat got it done for $0.28 versus $0.82. That's nearly 3x cheaper for the same task.  
  
I regularly test cheaper models on full app builds, and LongCat-2.5 from [@Meituan\_LongCat](https://x.com/Meituan_LongCat) looks like a strong option.  
  
With 1.6T total parameters, around 48B active per token, and native multimodal input, it’s built for long-horizon tasks. Its training includes sequences of up to 1M tokens, helping it stay on track through complex, multi-step projects.  
  
I gave both models the same one-line prompt in my own harness:  
  
"Build a playable Angry Birds-style browser game."  
  
Both games worked. LongCat-2.5’s version included three levels, three bird types, breakable wood, stone, and glass blocks, plus sound effects and star ratings.  
  
LongCat-2.5 completed the task for $0.28 in about 34 minutes, compared with $0.82 for Qwen3.8-Max. It also wrote its own physics tests along the way.  
  
About 4.7M of its 4.8M input tokens came from cache, keeping costs low across 53 agent turns. Cached input is just $0.006 per 1M tokens, while uncached input costs $0.30 and output costs $1.20 per 1M tokens.  
  
Try LongCat-2.5: [longcat.ai/platform/produ…](http://longcat.ai/platform/product?utm_source=e56)

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2117625508016054272/vid/avc1/1780x1080/Iq4G01VnTAzpigD7.mp4?tag=16)

[🔗 View on Twitter](https://x.com/omarsar0/status/2117625533794332885/video/1)

💬13🔄0❤️14👀1705📊12
