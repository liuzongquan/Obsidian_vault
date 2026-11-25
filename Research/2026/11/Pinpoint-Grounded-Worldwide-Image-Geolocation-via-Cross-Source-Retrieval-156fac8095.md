---
title: "Pinpoint: Grounded Worldwide Image Geolocation via Cross-Source Retrieval and Reranking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.04133"
tags: ["Pinpoint", "图像地理定位", "跨源检索重排"]
---

# Pinpoint: Grounded Worldwide Image Geolocation via Cross-Source Retrieval and Reranking

提出Pinpoint，融合互联网照片与街景的检索-重排流程，在IM2GPS3k、YFCC4k、OSV-5M上均达SOTA。

[阅读原文](https://arxiv.org/abs/2606.04133)

## 内容

arXiv:2606.04133v2 Announce Type: replace
Abstract: Image geolocation aims to estimate where a photograph was taken from its visual content. At worldwide scale, this remains challenging because visual evidence is often ambiguous, diverse, and unevenly distributed. Prior work has typically treated geolocation of ordinary internet photos and street-view imagery as separate tasks, despite their complementary strengths: internet photos better match the appearance distribution of user-captured queries, while street-view imagery provides denser, geographically grounded coverage. We present Pinpoint, a retrieve-and-rerank architecture that combines both sources in a coarse-to-fine pipeline. A contrastive image-GPS embedder is trained on both user-uploaded Flickr photos and street-view imagery, learning a shared image-GPS embedding space that is used to retrieve candidate locations. An attention-based reranker then rescores retrieved candidates by combining candidate-level visual and GPS features with cross-source evidence from nearby locations to ground the prediction. Unlike recent prior work, Pinpoint does not rely on multimodal large-language models, making inference faster and more reproducible. Pinpoint achieves state-of-the-art results across all metrics on standard benchmarks for internet photos (IM2GPS3k and YFCC4k) and street-view imagery (OSV-5M).
