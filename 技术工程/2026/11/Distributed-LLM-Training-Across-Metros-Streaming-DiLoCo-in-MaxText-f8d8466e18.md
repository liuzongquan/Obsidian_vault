---
title: "Distributed LLM Training Across Metros: Streaming DiLoCo in MaxText"
source: "Google Developers Blog"
category: "技术工程"
score: 83
published: ""
link: "https://developers.googleblog.com/distributed-llm-training-across-metros-streaming-diloco-in-maxtext/"
tags: ["DiLoCo", "MaxText", "跨数据中心训练"]
---

# Distributed LLM Training Across Metros: Streaming DiLoCo in MaxText

MaxText实现Streaming DiLoCo，流式传输参数片段跨地域训练LLM，跨切片通信量降低60倍以上。

[阅读原文](https://developers.googleblog.com/distributed-llm-training-across-metros-streaming-diloco-in-maxtext/)

## 内容

Streaming DiLoCo in MaxText enables developers to efficiently train large language models across geographically distributed TPU slices by streaming parameter fragments instead of synchronizing full models at every step. This approach slashes cross-slice communication volume by over 60× and eliminates network stalls, allowing seamless multi-datacenter scaling without degrading model convergence or quality.
