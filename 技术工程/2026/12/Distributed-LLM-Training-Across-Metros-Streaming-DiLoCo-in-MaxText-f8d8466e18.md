---
title: "Distributed LLM Training Across Metros: Streaming DiLoCo in MaxText"
source: "Google Developers Blog"
category: "技术工程"
score: 80
published: ""
link: "https://developers.googleblog.com/distributed-llm-training-across-metros-streaming-diloco-in-maxtext/"
tags: ["DiLoCo", "MaxText", "分布式训练"]
---

# Distributed LLM Training Across Metros: Streaming DiLoCo in MaxText

MaxText实现流式DiLoCo，跨地域TPU切片训练大模型时通信量降低60倍以上且不影响收敛。

[阅读原文](https://developers.googleblog.com/distributed-llm-training-across-metros-streaming-diloco-in-maxtext/)

## 内容

Streaming DiLoCo in MaxText enables developers to efficiently train large language models across geographically distributed TPU slices by streaming parameter fragments instead of synchronizing full models at every step. This approach slashes cross-slice communication volume by over 60× and eliminates network stalls, allowing seamless multi-datacenter scaling without degrading model convergence or quality.
