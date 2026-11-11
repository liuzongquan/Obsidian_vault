---
title: "Ever search your own data and get five results that are basically the same?\n\nAsk for \"the greatest a..."
source: "Weaviate • vector database(@weaviate_io)"
category: "综合"
score: 68
published: "2026-11-12T00:30:23+08:00"
link: "https://x.com/weaviate_io/status/2120554743718162857"
tags: ["Weaviate", "MMR", "多样性排序"]
---

# Ever search your own data and get five results that are basically the same?

Ask for "the greatest a...

Weaviate介绍多样性排序功能，基于MMR用一个diversity_weight参数平衡相关性与结果差异性。

[阅读原文](https://x.com/weaviate_io/status/2120554743718162857)

## 内容

Ever search your own data and get five results that are basically the same?  
  
Ask for "the greatest athlete of all time" and you might get five basketball players. Each result is relevant, but together they give you a very narrow answer.  
  
That's what 𝗗𝗶𝘃𝗲𝗿𝘀𝗶𝘁𝘆 𝗥𝗮𝗻𝗸𝗶𝗻𝗴 fixes.  
  
Vector search, BM25, and cross-encoders all score each document against the query and hand you the top-k. Nothing in that process asks "have I already returned something like this?"  
  
Diversity Ranking uses a classic idea, Maximal Marginal Relevance (MMR): at each selection step, pick the next result by balancing its relevance to the query against how dissimilar it is to what you've already picked. Your result list covers the topic instead of repeating one corner of it.  
  
Without it, you'd have to:  
  
1. Overfetch a big candidate pool  
2. Detect similarity or redundancy between candidates  
3. Write your own reranking stage  
4. Tune it  
5. Maintain that pipeline code forever  
  
With it, you just need to set 𝗼𝗻𝗲 𝗽𝗮𝗿𝗮𝗺𝗲𝘁𝗲𝗿: diversity\_weight  
  
The parameter runs from 0.0 to 1.0: values closer to 0 prioritize relevance, while values closer to 1 give more weight to div[qa.search](http://qa.search)ts.  
  
<https://t.co/WBFGwgX70P("the> greatest athlete of all time", limit=5, diversity\_weight=0.5)  
  
In the Weaviate , add `diversity\_selection=Diversity.mmr(...)` to a vector or hybrid query. `balance` works in the opposite direction: 0.0 favors diversity, 0.5 balances both, and 1.0 favors relevance.  
  
Read mor[docs.weaviate.io/query-agent/gu…](https://docs.weaviate.io/query-agent/guides/search_mode#diversity-ranking?utm_source=channels&utm_medium=w_social&utm_campaign=query_agent&utm_content=806749679)ent: https:[docs.weaviate.io/weaviate/searc…](https://docs.weaviate.io/weaviate/search/similarity#diversity-selection-mmr?utm_source=channels&utm_medium=w_social&utm_campaign=query_agent&utm_content=806749679)ase: <https://t.co/FDEsDrn2Lm>

[Your browser does not support the video tag.](https://video.twimg.com/ext_tw_video/2120554731319787520/pu/vid/avc1/1280x720/mXbkijVZfrXAVRrx.mp4?tag=12)

[🔗 View on Twitter](https://x.com/weaviate_io/status/2120554743718162857/video/1)

💬0🔄0❤️0👀170
