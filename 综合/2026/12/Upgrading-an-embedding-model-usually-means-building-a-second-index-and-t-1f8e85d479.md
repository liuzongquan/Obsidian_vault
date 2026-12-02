---
title: "Upgrading an embedding model usually means building a second index and temporarily storing twice as ..."
source: "Weaviate • vector database(@weaviate_io)"
category: "综合"
score: 72
published: "2026-12-02T20:00:31+08:00"
link: "https://x.com/weaviate_io/status/2128096974507327534"
tags: ["就地迁移嵌入", "z-score 融合", "NDCG"]
---

# Upgrading an embedding model usually means building a second index and temporarily storing twice as ...

Weaviate 研究嵌入模型就地迁移，提出参考 z-score 融合以避免检索质量下滑。

[阅读原文](https://x.com/weaviate_io/status/2128096974507327534)

## 内容

Upgrading an embedding model usually means building a second index and temporarily storing twice as many vectors.  
  
In resource constrained environments, or at large scale, this may not be practical.  
  
Migrating vectors in-place avoids the duplicate storage, but creates a different problem: old and new embeddings coexist in incompatible vector spaces, and search quality can fall sharply during the transition.  
  
In our experiments, naive Reciprocal Rank Fusion dropped by up to 𝟰𝟬% in NDCG[@10](https://x.com/10).  
  
Our latest research explores a different approach: 𝗿𝗲𝗳𝗲𝗿𝗲𝗻𝗰𝗲 𝘇-𝘀𝗰𝗼𝗿𝗲 𝗳𝘂𝘀𝗶𝗼𝗻. It uses a small reference set to make results from both models comparable while the migration is still underway.  
  
The full post explains how it works, how it performed across datasets, and when fine-tuned models may not need fusion at all[weaviate.io/blog/migrating…](https://weaviate.io/blog/migrating-embeddings-in-place?utm_source=x&utm_medium=w_social&utm_campaign=research)<https://t.co/ivFekoQslO>

![Tweet Image](https://pbs.twimg.com/media/HYiE670WoAA8wQy.jpg)

💬2🔄5❤️11👀462📊5
