---
title: "Announcing Long-Context Training on TPUs with MaxText Context Parallelism"
source: "Google Developers Blog"
category: "技术工程"
score: 83
published: ""
link: "https://developers.googleblog.com/announcing-long-context-training-on-tpus-with-maxtext-context-parallelism/"
tags: ["MaxText", "长上下文训练", "上下文并行"]
---

# Announcing Long-Context Training on TPUs with MaxText Context Parallelism

MaxText在TPU上通过四种上下文并行策略支持最长1400万token的长上下文训练，已发布于v0.2.4。

[阅读原文](https://developers.googleblog.com/announcing-long-context-training-on-tpus-with-maxtext-context-parallelism/)

## 内容

Google Cloud's MaxText framework now supports long-context training up to 14 million tokens on Cloud TPUs by implementing four context-parallel strategies: All-gather, A2A, P2P, and USP. Powered by the Tokamax Splash Attention kernel, these strategies effectively manage attention compute and memory bottlenecks without materializing full key-value sequences in high-bandwidth memory. Developers can adopt these capabilities in MaxText v0.2.4 to achieve high Model FLOPs Utilization (MFU) across large-scale model training workflows.
