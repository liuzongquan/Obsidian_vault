---
title: "Efficient Agentic Audio-Visual Question Answering through Toolset Pruning and Modality Consolidation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.38960"
tags: ["AVQA", "工具剪枝", "全模态"]
---

# Efficient Agentic Audio-Visual Question Answering through Toolset Pruning and Modality Consolidation

通过工具集剪枝与模态合并，把全模态Agent压缩为双工具流程，AVQA精度相当或更好而推理成本降低约70%。

[阅读原文](https://arxiv.org/abs/2610.38960)

## 内容

arXiv:2610.38960v2 Announce Type: replace
Abstract: Fine-grained audio-visual question answering (AVQA) requires models to resolve complex cross-modal correspondences and temporally grounding from sparsely distributed evidence. Omni-modal agents, which autonomously orchestrate perception tools to actively collect evidence, achieve strong performance, but it remains unclear whether active perception from both audio and visual modalities depends on broad specialized toolsets, especially audio or visual modality-specific tools. Such systems may also introduce long execution trajectories and substantial inference cost. We investigate whether comparable performance can be retained with a compact workflow exposing only essential perceptual capabilities. Starting from the specialized-tool OmniAgent, we conduct staged controlled experiments that prune the toolset and progressively consolidate modality-specific tools into omni-modal tools, motivating a two-tool agent comprising only Omni-modal captioning and Omni-modal QA. Across three widely used AVQA benchmarks, our compact agent achieves comparable or better accuracy than the specialized-tool agent while reducing inference cost by around 70%.
