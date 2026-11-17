---
title: "Meet to-weaviate CLI!\n\nAn open-source tool for migrating your data to Weaviate from other vector dat..."
source: "Weaviate • vector database(@weaviate_io)"
category: "综合"
score: 66
published: "2026-11-17T22:00:06+08:00"
link: "https://x.com/weaviate_io/status/2122691250901889326"
tags: ["to-weaviate", "Weaviate", "Chroma迁移"]
---

# Meet to-weaviate CLI!

An open-source tool for migrating your data to Weaviate from other vector dat...

Weaviate 开源 to-weaviate CLI，支持从 Chroma 等向量库迁移数据并支持校验与增量同步。

[阅读原文](https://x.com/weaviate_io/status/2122691250901889326)

## 内容

Meet to-weaviate CLI!  
  
An open-source tool for migrating your data to Weaviate from other vector databases.  
  
Chroma is the first supported source. If you’re on Chroma Cloud, it stops accepting writes on December 7 and stops serving reads on December 22, so now is a good time to plan your move.   
  
1. Inspect and plan. `to-weaviate inspect chroma` reads your collections and drafts a plan you review before anything is written.  
2. Copy and sync. `copy` moves IDs, vectors, text and metadata, and resumes where it left off. Once writes are paused, `sync --prune` catches up recent changes.  
3. Verify and switch. `verify` compares counts, IDs and a sample of records, then you move your app’s traffic.  
  
Get started: pip install to-weaviate  
  
[github.com/weaviate/to-we…](https://github.com/weaviate/to-weaviate)  
  
Want help planning your move? Talk to us or start free on Weaviate Cloud.  
  
[weaviate.io/migrate-from-c…](https://weaviate.io/migrate-from-chroma?utm_source=x&utm_medium=social&utm_campaign=to-weaviate-launch&utm_content=chroma-migration)

![Tweet Image](https://pbs.twimg.com/media/HXVQcY8WYAAZ7St.jpg)

💬0🔄0❤️1👀101
