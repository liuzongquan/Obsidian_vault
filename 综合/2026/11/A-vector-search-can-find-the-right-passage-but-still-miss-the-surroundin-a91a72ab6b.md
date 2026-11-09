---
title: "A vector search can find the right passage but still miss the surrounding instructions.\n\n𝗜𝗻 ..."
source: "Milvus(@milvusio)"
category: "综合"
score: 64
published: "2026-11-09T23:20:00+08:00"
link: "https://x.com/milvusio/status/2119812254594130398"
tags: ["Milvus 3.0", "StructArray", "RAG"]
---

# A vector search can find the right passage but still miss the surrounding instructions.

𝗜𝗻 ...

Milvus 3.0 webinar演示用StructArray一次检索命中分块及其相邻上下文，减少额外查询。

[阅读原文](https://x.com/milvusio/status/2119812254594130398)

## 内容

A vector search can find the right passage but still miss the surrounding instructions.  
  
𝗜𝗻 𝗼𝘂𝗿 𝗠𝗶𝗹𝘃𝘂𝘀 𝟯.𝟬 𝘄𝗲𝗯𝗶𝗻𝗮𝗿, 𝗥𝗼𝗵𝗶𝘁 𝗡𝗶𝗷𝗵𝗮𝘄𝗮𝗻 𝘀𝗵𝗼𝘄𝘀 𝗵𝗼𝘄 𝘁𝗼 𝘂𝘀𝗲 𝗦𝘁𝗿𝘂𝗰𝘁𝗔𝗿𝗿𝗮𝘆 𝘁𝗼 𝗳𝗲𝘁𝗰𝗵 𝗮 𝗺𝗮𝘁𝗰𝗵𝗶𝗻𝗴 𝗰𝗵𝘂𝗻𝗸 𝗮𝗻𝗱 𝗶𝘁𝘀 𝗻𝗲𝗶𝗴𝗵𝗯𝗼𝘂𝗿𝘀 𝗶𝗻 𝗮 𝘀𝗶𝗻𝗴𝗹𝗲 𝗰𝗮𝗹𝗹.  
  
When a RAG pipeline stores each chunk as a separate row, getting the surrounding text can take an extra query. StructArray stores the whole document as one entity, with chunks in their original order. Each chunk has its own text and vector, so you can still search at the passage level.  
  
His demo uses a guide to buying car rims, split into eight chunks. The search hits the paragraph about bolt patterns at offset=1. By requesting the chunk text in output\_fields, the app can pull chunks 0, 1, and 2 from the same resp[youtube.com/watch?v=OT9XKJ…](https://www.youtube.com/watch?v=OT9XKJAcDGI)he#Milvus#RAGi#VectorDatabasek the full webinar on YouTube for schema and queries. <https://t.co/F1d3RNWm6o>#Milvus#RAG#VectorDatabase

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2119754327715950592/vid/avc1/1920x1080/oFEkTuBhmWlWTIPY.mp4?tag=29)

[🔗 View on Twitter](https://x.com/milvusio/status/2119812254594130398/video/1)

💬0🔄1❤️1👀200📊1
