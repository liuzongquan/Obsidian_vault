---
title: "Near-duplicate detection is a common challenge in large-scale document ingestion.\n\nIn web crawls and..."
source: "Milvus(@milvusio)"
category: "综合"
score: 68
published: "2026-11-19T23:20:00+08:00"
link: "https://x.com/milvusio/status/2123436133677744544"
tags: ["Milvus 3.0", "MinHash", "近重复检测"]
---

# Near-duplicate detection is a common challenge in large-scale document ingestion.

In web crawls and...

Milvus 3.0内置MinHash与LSH索引，支持文档入库时的近重复检测。

[阅读原文](https://x.com/milvusio/status/2123436133677744544)

## 内容

Near-duplicate detection is a common challenge in large-scale document ingestion.  
  
In web crawls and content pipelines, the same document often appears in slightly different versions: updated titles, modified boilerplate, or minor content edits. Exact hashing misses these variants, while exhaustive pairwise similarity comparisons become expensive as the corpus grows.  
  
𝗠𝗶𝗹𝘃𝘂𝘀 𝟯.𝟬 𝗯𝗿𝗶𝗻𝗴𝘀 𝗠𝗶𝗻𝗛𝗮𝘀𝗵-𝗯𝗮𝘀𝗲𝗱 𝗻𝗲𝗮𝗿-𝗱𝘂𝗽𝗹𝗶𝗰𝗮𝘁𝗲 𝗱𝗲𝘁𝗲𝗰𝘁𝗶𝗼𝗻 𝗱𝗶𝗿𝗲𝗰𝘁𝗹𝘆 𝗶𝗻𝘁𝗼 𝘁𝗵𝗲 𝗱𝗮𝘁𝗮𝗯𝗮𝘀𝗲.  
 • 𝗠𝗶𝗻𝗛𝗮𝘀𝗵 𝗙𝘂𝗻𝗰𝘁𝗶𝗼𝗻 converts raw text into compact binary signatures that approximate Jaccard similarity over text shingles.  
 • 𝗠𝗜𝗡𝗛𝗔𝗦𝗛\_𝗟𝗦𝗛 𝗶𝗻𝗱𝗲𝘅 uses locality-sensitive hashing to efficiently retrieve likely matches without scanning every document pair.  
  
Both ingestion and search accept raw text. Milvus handles signature generation automatically, so there's no need for an embedding model or a separate MinHash generation pipeline.  
  
You can use this in document ingestion pipelines to check incoming content against an existing corpus before inserting it, with optional Jaccard refinement to improve candidate ranking.  
  
𝗧𝗵𝗶𝘀 𝗶𝘀 𝗰𝗼𝗻𝘁𝗲𝗻𝘁-𝗼𝘃𝗲𝗿𝗹𝗮𝗽 𝗱𝗲𝘁𝗲𝗰𝘁𝗶𝗼𝗻, 𝗻𝗼𝘁 𝘀𝗲[milvus.io/docs/minhash-f…](https://milvus.io/docs/minhash-function.md?utm_source=X)�#Milvusal#VectorDatabasee#OpenSource, web corpus cleaning, and LLM training data preparation.  
  
Explore the implementation:  
<https://t.co/o4G3CnDYFB>#Milvus#VectorDatabase#OpenSource

![Tweet Image](https://pbs.twimg.com/media/HXfCDzDaoAAe2hj.jpg)

💬0🔄0❤️0👀57
