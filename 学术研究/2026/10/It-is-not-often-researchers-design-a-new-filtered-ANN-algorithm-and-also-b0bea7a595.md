---
title: "It is not often researchers design a new filtered ANN algorithm and also implement it in Weaviate bu..."
source: "Weaviate • vector database(@weaviate_io)"
category: "学术研究"
score: 78
published: "2026-10-14T21:01:44+08:00"
link: "https://x.com/weaviate_io/status/2110355374314307719"
tags: ["PathSeer", "Weaviate 1.40", "过滤向量搜索"]
---

# It is not often researchers design a new filtered ANN algorithm and also implement it in Weaviate bu...

Weaviate官方发布PathSeer过滤ANN算法，已内置1.40版本，基准测试中几乎全场景最快且无需重建索引。

[阅读原文](https://x.com/weaviate_io/status/2110355374314307719)

## 内容

It is not often researchers design a new filtered ANN algorithm and also implement it in Weaviate but we are happy when this occurs!  
  
PathSeer, now available in Weaviate 1.40, makes that decision dynamically to improve search without query-specific tuning.  
  
In our benchmarks, PathSeer was the fastest strategy across almost every workload tested, including all six production-like conjunction filters.  
  
It also works with existing HNSW indexes, so you can switch an existing collection without reindexing:   
  
"filterStrategy": "pathseer"  
  
Read the full breakdown:  
[weaviate.io/blog/pathseer-…](https://weaviate.io/blog/pathseer-filtered-vector-search?utm_source=x&utm_medium=social&utm_campaign=pathseer)

![Tweet Image](https://pbs.twimg.com/media/HUl9B2PXEAA7HHn.jpg)

💬1🔄2❤️6👀289📊3
