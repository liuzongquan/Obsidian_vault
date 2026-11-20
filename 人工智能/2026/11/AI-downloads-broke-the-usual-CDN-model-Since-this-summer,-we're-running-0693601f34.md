---
title: "AI downloads broke the usual CDN model\n\nSince this summer, we're running our own CDN at Hugging Face..."
source: "Thomas Wolf(@Thom_Wolf)"
category: "人工智能"
score: 75
published: "2026-11-21T02:55:42+08:00"
link: "https://x.com/Thom_Wolf/status/2123852806213730744"
tags: ["自建 CDN", "Hugging Face", "每秒420GB"]
---

# AI downloads broke the usual CDN model

Since this summer, we're running our own CDN at Hugging Face...

Hugging Face 自建 CDN，月流量近 1EB、每秒约 420GB，专为超大模型文件下载设计。

[阅读原文](https://x.com/Thom_Wolf/status/2123852806213730744)

## 内容

AI downloads broke the usual CDN model  
  
Since this summer, we're running our own CDN at Hugging Face. It's shipping almost 1 exabyte per month, which means, in practice, about 420 GB every second, through 80,000 requests per second.  
  
Why did we need to build our own?  
  
Well, CDNs were designed to ship many small web files to many people. AI downloads are pretty different: it's a few enormous files, a significant part of them pulled by machines.  
  
This changes a lot of design assumptions.  
  
You're not caching small objects close to users in hundreds of cities anymore: these users are for a big part GPU clusters sitting in a handful of cloud regions.  
  
And a cached web page is useful to 1,000 visitors, while a cached 1,000 GB model is useful to far fewer clients, but each one wants all of it, immediately.  
  
So we've built our own CDN, with caches adapted to massive objects, able to handle release-day mega-floods and multiple giant datasets and trending models being pulled at once.  
  
The team made a live map of it at [huggingface-cdn-live.static.hf.space/index.html](https://huggingface-cdn-live.static.hf.space/index.html)  
  
Hard to stop watching it - it's quite mesmerizing

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2123851902131511296/vid/avc1/2780x1962/_-RvOh3N1LKpAWy9.mp4?tag=29)

[🔗 View on Twitter](https://x.com/Thom_Wolf/status/2123852806213730744/video/1)

💬4🔄2❤️13👀1176📊6
