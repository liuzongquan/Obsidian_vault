---
title: "Think Visually Across Space and Time: Grounded Reasoning for Video Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25090"
tags: ["TCoVP", "视频推理分割", "视觉链式推理"]
---

# Think Visually Across Space and Time: Grounded Reasoning for Video Segmentation

提出时间化视频原语链TCoVP，将实体引用与时空证据组织为推理链，在5个VRS基准与3种骨干上验证。

[阅读原文](https://arxiv.org/abs/2610.25090)

## 内容

arXiv:2610.25090v1 Announce Type: new
Abstract: Video Reasoning Segmentation (VRS) requires a model to identify an implicitly described target and predict its pixel-level mask trajectory, while resolving the spatial relations and temporal events that determine the answer. Text-only Chain-of-Thought (CoT) can explain a target choice without making the underlying visual references explicit, leaving a \emph{video reference gap} between linguistic inference and the evidence distributed across frames. We introduce \textbf{Temporal Chain of Video Primitives (TCoVP)}, a spatiotemporally grounded form of Video CoT that organizes query-relevant observations into a chronological reasoning chain. Each primitive associates an entity reference with temporal support and timestamped spatial evidence, and the chain interleaves these references with language to guide reasoning about which entity is relevant, when the queried event holds, and where its evidence appears. The selected target primitives then provide box prompts and temporal support for video mask prediction. We construct TCoVP-SFT-15k and TCoVP-RL-13k to learn this representation through supervised fine-tuning and chain-aligned reinforcement learning. Extensive experiments across five VRS benchmarks and three model backbones demonstrate the strong performance of TCoVP, highlighting the effectiveness of organizing spatial and temporal evidence within the reasoning process. All models and code will be publicly released. Project page: \url{https://victor-wjw.github.io/TCoVP/}
