---
title: "ViHoRec: A Quality-Controlled Vietnamese Hotel Recommendation Dataset and Short-History Benchmark"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.12946"
tags: ["ViHoRec", "越南语", "酒店推荐"]
---

# ViHoRec: A Quality-Controlled Vietnamese Hotel Recommendation Dataset and Short-History Benchmark

发布ViHoRec越南酒店推荐数据集，含1.79万交互并建立短历史推荐基准。

[阅读原文](https://arxiv.org/abs/2607.12946)

## 内容

arXiv:2607.12946v2 Announce Type: replace-cross
Abstract: Public recommendation resources for Vietnamese are scarce, and hotel data add two construction problems: one property is listed under different names on different booking platforms, and reviewers are exposed only through short display names. We release ViHoRec, 17,911 interactions between 6,822 reviewer keys and 560 hotels in nine Vietnamese destinations, collected from Booking.com, Traveloka, and Ivivu, with content metadata for 309 hotels. The pipeline resolves listings with a city- and type-aware key, audits quality with reproducible checks, and replaces display names with HMAC-SHA256 pseudonyms. On 426 stratified candidate pairs the released resolver makes no false merge and misses one of 22 duplicates, and correcting the miss leaves the benchmark unchanged. Because a key is a display name rather than a person, the short-history benchmark is reported on the released 798-key split and repeated on a stricter 481-key pool. All comparable models share one protocol: training history only at test time, the full 535-hotel catalogue, training items masked, and validation used only for model selection. SASRec reaches Recall@10 of 0.168 +- 0.006 over five seeds against 0.129 for UserKNN; on the stricter pool the two are not significantly different. A history-gated fusion of UserKNN and content is released as a diagnostic baseline; its differences from UserKNN are not significant globally or in any history bucket. Available dataset at https://huggingface.co/datasets/MinhDS/ViHoRec
