---
title: "𝗪𝗵𝗲𝗻 𝘀𝗵𝗼𝘂𝗹𝗱 𝘆𝗼𝘂 𝘂𝘀𝗲 𝗛𝗡𝗦𝗪 𝗶𝗻 𝗠𝗶𝗹𝘃𝘂𝘀?\nHNSW is a good starting point for lo..."
source: "Milvus(@milvusio)"
category: "综合"
score: 64
published: "2026-12-04T12:01:50+08:00"
link: "https://x.com/milvusio/status/2128701287185453365"
tags: ["Milvus", "HNSW", "ef参数"]
---

# 𝗪𝗵𝗲𝗻 𝘀𝗵𝗼𝘂𝗹𝗱 𝘆𝗼𝘂 𝘂𝘀𝗲 𝗛𝗡𝗦𝗪 𝗶𝗻 𝗠𝗶𝗹𝘃𝘂𝘀?
HNSW is a good starting point for lo...

Milvus 官方账号讲解 HNSW 索引适用场景及 M、efConstruction、ef 等参数调优。

[阅读原文](https://x.com/milvusio/status/2128701287185453365)

## 内容

𝗪𝗵𝗲𝗻 𝘀𝗵𝗼𝘂𝗹𝗱 𝘆𝗼𝘂 𝘂𝘀𝗲 𝗛𝗡𝗦𝗪 𝗶𝗻 𝗠𝗶𝗹𝘃𝘂𝘀?  
HNSW is a good starting point for low-latency, high-recall vector search when the vectors and the graph fit comfortably in RAM. Think real-time recommendations or RAG retrieval.  
  
HNSW searches a layered graph. The upper layers guide it toward promising areas, and the bottom layer searches those neighborhoods in more detail.  
  
• 𝗠 controls how densely connected the graph is. More links can improve recall, use more RAM, and slow down index builds.  
• 𝗲𝗳𝗖𝗼𝗻𝘀𝘁𝗿𝘂𝗰𝘁𝗶𝗼𝗻 controls how many candidate neighbors HNSW considers during the build. A larger pool can improve graph quality and takes longer to evaluate.  
• 𝗲𝗳 controls how broadly HNSW searches at query time. Raising it can improve recall at the cost of higher latency. You can tune it without rebuilding the index.  
  
If RAM is tight, HNSW\_SQ and HNSW\_PQ compress the vectors while keeping the graph. For cluster-based search, IVF\_FLAT keeps the original vectors and IVF\_PQ compresses them. If the dataset exceeds available RAM, benchmark DISKANN on a fast SSD.  
  
Start by tuning ef on representative queries. Measure recall[@k](https://x.com/k) against exact search results and track p95 latency at your expected concurrency. Revisit the build settings if query-time tuning falls shor[milvus.io/docs/hnsw.md](https://milvus.io/docs/hnsw.md)us#Milvusun#VectorDatabases#OpenSourceBK28axJ  
  
#Milvus#VectorDatabase#OpenSource

![Tweet Image](https://pbs.twimg.com/media/HYqqd1PaEAAQPHR.jpg)

💬0🔄0❤️0👀112
