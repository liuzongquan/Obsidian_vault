---
title: "Video MLLMs Are Implicitly Early In-Fusion: Architectural Lessons for Native Video Training"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35913"
tags: ["视频MLLM", "早期融合", "架构分析"]
---

# Video MLLMs Are Implicitly Early In-Fusion: Architectural Lessons for Native Video Training

通过注意力阻断与帧序漂移分析五个视频MLLM，发现跨帧注意力仅在下半层起作用并提出原生视频架构设计建议。

[阅读原文](https://arxiv.org/abs/2611.35913)

## 内容

arXiv:2611.35913v1 Announce Type: cross
Abstract: Most video multimodal large language models (MLLMs) process vision with a standalone encoder, or duplicate modality-specific parameters in every layer. Recent work on static images shows that placing dedicated visual capacity only in the early decoder layers, a design called early in-fusion, is sufficient. Video additionally requires binding information across frames, and whether early in-fusion extends to video remains open. In this paper, we examine where this binding occurs in existing video MLLMs. We analyze five open-weights models from the Gemma 4 and Qwen3-VL families, spanning encoder-free, ViT-equipped, dense, and sparse MoE designs. Using training-free prefix attention knockouts and forward-versus-reversed frame drift on Video-Index, we find three consistent patterns. First, cross-frame attention matters only in the lower half of every model: blocking it beyond half depth shifts decision preservation by at most 3.1 points. Second, in encoder-free Gemma 4 12B, the first eighth of layers encodes each frame independently of other frames and of the prompt, retaining 91.2% of baseline decisions under joint isolation. Under the same isolation, however, Qwen3-VL loses 16-23 points more than under either single-axis knockout, for reasons not yet determined. Third, in hybrid sliding-window decoders, temporal drift peaks at global attention layers. Together, these measurements inform three design choices for native video MLLMs: how deep dedicated visual capacity should extend, when joint visual isolation is safe, and where global attention layers belong.
