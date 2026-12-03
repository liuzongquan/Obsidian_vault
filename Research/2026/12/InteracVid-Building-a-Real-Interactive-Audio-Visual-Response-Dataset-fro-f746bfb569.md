---
title: "InteracVid: Building a Real Interactive Audio-Visual Response Dataset from Live-Chat Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.01157"
tags: ["InteracVid", "音视频生成", "直播数据"]
---

# InteracVid: Building a Real Interactive Audio-Visual Response Dataset from Live-Chat Videos

发布首个开源大规模交互式音视频响应数据集InteracVid，从5.9万直播视频提取45.4万上下文-查询-响应对，微调提升交互规划与音视频生成。

[阅读原文](https://arxiv.org/abs/2608.01157)

## 内容

arXiv:2608.01157v2 Announce Type: replace
Abstract: Audio-video generative models can synthesize high-fidelity synchronized content, but their supervision remains largely \emph{descriptive}: models render captions rather than respond to user interactions. We introduce \textbf{InteracVid}, \emph{the first open-source large-scale dataset for interactive audio-visual response generation}. Each sample couples preceding audio-visual context and a real or reconstructed user query with a real response. A metadata-aware pipeline extracts over \textbf{454K} context-query-response triplets from more than \textbf{59K} livestream videos, spanning conversation-centered, object-centric, procedural, embodied, and screen-based scenarios. A ten-rater study validates the causal plausibility, naturalness, and temporal completeness of interactions in both query branches. On a held-out benchmark of \textbf{100} genuine live-chat queries, fine-tuning on InteracVid improves both interaction planning and audio-video response generation. Independent human evaluation reproduces the system ranking and conclusions obtained with our automatic judge. These results highlight interaction-structured supervision as a foundation for grounded multimodal assistants, avatars, and embodied agents.
