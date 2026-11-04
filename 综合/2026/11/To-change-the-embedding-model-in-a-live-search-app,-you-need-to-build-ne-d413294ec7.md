---
title: "To change the embedding model in a live search app, you need to build new document vectors while the..."
source: "Milvus(@milvusio)"
category: "综合"
score: 70
published: "2026-11-03T23:05:00+08:00"
link: "https://x.com/milvusio/status/2117634153403289669"
tags: ["Milvus 3.0", "向量迁移", "BGE模型"]
---

# To change the embedding model in a live search app, you need to build new document vectors while the...

Milvus 3.0支持在同一集合保留新旧向量，实现embedding模型在线平滑切换并给出实测Recall提升。

[阅读原文](https://x.com/milvusio/status/2117634153403289669)

## 内容

To change the embedding model in a live search app, you need to build new document vectors while the old ones remain searchable.  
  
𝗠𝗶𝗹𝘃𝘂𝘀 𝟯.𝟬 𝗹𝗲𝘁𝘀 𝘆𝗼𝘂 𝗸𝗲𝗲𝗽 𝗯𝗼𝘁𝗵 𝘀𝗲𝘁𝘀 𝗼𝗳 𝘃𝗲𝗰𝘁𝗼𝗿𝘀 𝗶𝗻 𝘁𝗵𝗲 𝘀𝗮𝗺𝗲 𝗰𝗼𝗹𝗹𝗲𝗰𝘁𝗶𝗼𝗻 𝗱𝘂𝗿𝗶𝗻𝗴 𝘁𝗵𝗲 𝘁𝗿𝗮𝗻𝘀𝗶𝘁𝗶𝗼𝗻.  
  
𝗢𝘂𝗿 𝗻𝗲𝘄 𝘄𝗮𝗹𝗸𝘁𝗵𝗿𝗼𝘂𝗴𝗵 𝗰𝗼𝘃𝗲𝗿𝘀 𝘁𝗵𝗲 𝗽𝗿𝗼𝗰𝗲𝘀𝘀:  
1. Add the new vector field and index.  
2. Backfill it using existing document IDs, while keeping new and updated documents in sync.  
3. Check that the vectors and index are ready, then evaluate both models on the same queries.  
4. Shift traffic gradually. Pair each query model with the field containing its document vectors.  
5. After the rollout is stable and old requests have finished, remove the old field.  
  
In the SciFact example, upgrading from BGE-small-en-v1.5 to BGE-base-en-v1.5 raised Recall[@10](https://x.com/10) from 0.8362 to 0.8742 across 300 test queries. Your resul[milvus.io/blog/milvus-3-…](https://milvus.io/blog/milvus-3-0-embedding-model-migration.md)data, which is why the evaluation and rollback steps matter.  
  
Read the walkthrough: <https://t.co/gR0JssgulR>

![Tweet Image](https://pbs.twimg.com/media/HWMWSH9bUAEVDLz.jpg)

💬1🔄0❤️1👀210📊2
