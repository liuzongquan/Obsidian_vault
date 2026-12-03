---
title: "Do Large VLMs Understand Spatial Relations? Benchmarking Omni-relation Spatial Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02015"
tags: ["CoSpatial-Bench", "空间关系", "VLM评测"]
---

# Do Large VLMs Understand Spatial Relations? Benchmarking Omni-relation Spatial Understanding

论文提出 CoSpatial-Bench 评测 VLM 空间关系完备性，13 个模型最高精确匹配仅 33.13%，并给出 PEFC 奖励。

[阅读原文](https://arxiv.org/abs/2612.02015)

## 内容

arXiv:2612.02015v2 Announce Type: replace
Abstract: Robotic interaction involves interpreting descriptions of a target relative to different objects and reference frames, yet recognizing one valid description does not establish complete recognition. We introduce CoSpatial-Bench to evaluate relational completeness in vision-language models (VLMs), requiring them to select all and only valid descriptions of one target from a supplied candidate set spanning different spatial relations and reference objects. Valid descriptions must answer the question under the applicable reference frame, with all material claims supported by visual evidence. Across 13 VLMs, the highest exact-match accuracy on the original (Base) benchmark is 33.13% in our main evaluation setting. On 53.9% of multi-answer Base questions, Gemini 3.8 Flash selects only valid descriptions but omits other valid ones. Equal exact-match scores also conceal different balances of omissions and false selections. A six-model diagnostic study finds that omissions persist under caption-supported retries; qualitative analyses of recorded model explanations reveal unsupported spatial inferences, disregarded conditions, and added semantic restrictions. These omission and false-selection patterns motivate Penalized Error-Free Coverage (PEFC), a training reward that credits error-free coverage while penalizing false selections. We construct a separate training corpus for a GRPO reward comparison on Qwen3.5-4B. PEFC improves complete-set recognition and error-free coverage while reducing false selections relative to Exact Match and Error-Free Coverage rewards. Our codes are available at https://github.com/zhouzjj/CoSpatial-Bench.
