---
title: "Going Down Memory Lane: Scaling Tokens for Video Stream Understanding with Dynamic KV-Cache Memory"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.18434"
tags: ["MemStream", "KV缓存", "视频流理解"]
---

# Going Down Memory Lane: Scaling Tokens for Video Stream Understanding with Dynamic KV-Cache Memory

提出MemStream自适应选择与免训练检索集成，减少视频KV缓存冗余，在CG-Bench等长视频基准上较ReKV提升8.0/8.5/2.4个百分点。

[阅读原文](https://arxiv.org/abs/2602.18434)

## 内容

arXiv:2602.18434v2 Announce Type: replace
Abstract: Online video understanding requires models to robustly encode, store, and retrieve information from a continuous stream to support accurate question answering. Existing approaches rely on key--value caching to accumulate frame-level representations over time, but allocate only a limited token budget per frame, causing loss of fine-grained visual detail. We find that naively scaling this budget harms retrieval quality and question-answering performance, as denser token streams introduce redundancy that degrades query--frame similarity. To address this, we first introduce an adaptive selection strategy that reduces token redundancy while preserving local spatiotemporal information. Second, we propose a training-free retrieval ensemble that leverages external models to better identify relevant frames. Our method, \textbf{MemStream}, achieves +8.0\% on CG-Bench, +8.5\% on LVBench, and +2.4\% on VideoMME (Long) over ReKV with Qwen2.5-VL-7B. Furthermore, we show that MemStream consistently improves performance across several Video-LLMs for long-video understanding.
