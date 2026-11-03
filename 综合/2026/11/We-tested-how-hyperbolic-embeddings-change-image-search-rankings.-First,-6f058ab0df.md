---
title: "We tested how hyperbolic embeddings change image search rankings.\n\nFirst, we compared Hyper3-CLIP V1..."
source: "Milvus(@milvusio)"
category: "综合"
score: 74
published: "2026-11-02T23:05:00+08:00"
link: "https://x.com/milvusio/status/2117271765219205149"
tags: ["Hyper3-CLIP", "双曲嵌入", "图像检索"]
---

# We tested how hyperbolic embeddings change image search rankings.

First, we compared Hyper3-CLIP V1...

Milvus实测双曲嵌入对图像检索排序的影响，分类提升但类目检索落后。

[阅读原文](https://x.com/milvusio/status/2117271765219205149)

## 内容

We tested how hyperbolic embeddings change image search rankings.  
  
First, we compared Hyper3-CLIP V1 with OpenAI CLIP. Then we scored the same V1 embeddings with Lorentz (full hyperbolic geometry) and cosine (direction only) to isolate the effect of the geometry.  
  
On 50,000 ImageNet validation images, Lorentz raised V1’s classification accuracy from 𝟱𝟬.𝟭𝟰% 𝘁𝗼 𝟱𝟭.𝟬𝟲%. But across 132 broad category searches such as “bird,” it trailed cosine by 𝟮.𝟮 𝗮𝘃𝗲𝗿𝗮𝗴𝗲 𝗽𝗿𝗲𝗰𝗶𝘀𝗶𝗼𝗻 𝗽𝗼𝗶𝗻𝘁𝘀. Its remaining classification errors did not land closer to the right category either.  
  
Against CLIP, V1 did better at finding the right image for a descriptive caption and at distinguishing “a dog on a sofa” from “a sofa on a dog.” CLIP led by 6.4 average precision points on our ImageNet broad category searches, with rare taxonomy terms accounting for much of the gap. In a smaller COCO test covering three broad concepts, V1 led instead.  
  
Our takeaway: Hyper3-CLIP V1 is worth testing when users search for images with descriptive captions. For broad category search, evaluate the words your users actually type and compare Lorentz with cosine on your own data. Milvus can run hyperbolic ranking with a standard inner product [milvus.io/blog/what-hype…](https://milvus.io/blog/what-hyperbolic-geometry-does-to-ranking.md)xperiment: <https://t.co/UWlkSaC3Tw>

![Tweet Image](https://pbs.twimg.com/media/HWHLQoKacAAjcGI.jpg)

💬0🔄0❤️0👀190
