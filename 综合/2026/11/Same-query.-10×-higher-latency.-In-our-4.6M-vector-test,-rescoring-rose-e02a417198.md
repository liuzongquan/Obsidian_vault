---
title: "Same query. 10× higher latency.\n\nIn our 4.6M-vector test, rescoring rose from 4.1ms to 43.4ms when R..."
source: "Qdrant(@qdrant_engine)"
category: "综合"
score: 65
published: "2026-11-02T22:00:02+08:00"
link: "https://x.com/qdrant_engine/status/2117255417562792438"
tags: ["Qdrant", "向量检索", "内存"]
---

# Same query. 10× higher latency.

In our 4.6M-vector test, rescoring rose from 4.1ms to 43.4ms when R...

Qdrant实测内存从12GiB降至4GiB时，重排延迟由4.1ms升至43.4ms。

[阅读原文](https://x.com/qdrant_engine/status/2117255417562792438)

## 内容

Same query. 10× higher latency.  
  
In our 4.6M-vector test, rescoring rose from 4.1ms to 43.4ms when RAM dropped from 12 to 4 GiB.  
  
The culprit? Reading original vectors from disk.  
  
Why memory limits matter:  
  
[qdrant.tech/articles/when-…](https://qdrant.tech/articles/when-your-collection-outgrows-ram/)

![Tweet Image](https://pbs.twimg.com/media/HU3Mi1laMAARn1f.jpg)

💬2🔄4❤️22👀1038📊7
