---
title: "Memory as Weights: Internalizing Long-Term History for Streaming Videos"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22070"
tags: ["MaLoW", "流式视频", "LoRA记忆"]
---

# Memory as Weights: Internalizing Long-Term History for Streaming Videos

论文提出MaLoW把历史内化为LoRA权重，OVO-Bench backward提升3.9–11.8%，WidowX成功率升9.3%。

[阅读原文](https://arxiv.org/abs/2610.22070)

## 内容

arXiv:2610.22070v1 Announce Type: cross
Abstract: Streaming vision-language models (VLMs) must continuously integrate information from the past while remaining responsive to current observations and user queries. Existing memory mechanisms typically compress, retrieve, or cache historical observations and reintroduce them into the input context, forcing historical memory and current observations to compete for limited context. We propose MaLoW, a streaming memory framework that instead internalizes historical context into evolving lightweight parameter updates. MaLoW uses a recurrent HyperNetwork to incrementally consolidate incoming video observations into fixed-size LoRA weights, allowing historical information to be carried forward without revisiting the full video stream. In doing so, MaLoW represents history as weights, while keeping the current observation as input. To support training, we further construct MaLoW-Instruct, a large-scale streaming video dataset containing 381K question-answer pairs over 56K videos. We conduct extensive experiments to demonstrate that MaLoW achieves strong performance on OVO-Bench, StreamingBench, and StreamArena. On the backward split of OVO-Bench, MaLoW outperforms prior memory approaches by 3.9% to 11.8% across different video backbones while incurring only modest latency overhead. Beyond streaming video understanding, MaLoW also generalizes to vision-language-action models, improving the action success rate on Simpler WidowX by 9.3%.
