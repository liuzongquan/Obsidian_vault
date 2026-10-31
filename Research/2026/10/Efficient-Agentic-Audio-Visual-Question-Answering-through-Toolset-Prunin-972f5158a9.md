---
title: "Efficient Agentic Audio-Visual Question Answering through Toolset Pruning and Modality Consolidation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38960"
tags: ["AVQA", "工具集剪枝", "全模态智能体"]
---

# Efficient Agentic Audio-Visual Question Answering through Toolset Pruning and Modality Consolidation

论文将全模态智能体的工具集剪枝并合并为两个工具，在三个音视频问答基准上保持精度并降低约70%推理成本。

[阅读原文](https://arxiv.org/abs/2610.38960)

## 内容

arXiv:2610.38960v1 Announce Type: new
Abstract: Fine-grained audio-visual question answering (AVQA) requires models to resolve complex cross-modal correspondences and temporally grounding from sparsely distributed evidence. Omni-modal agents, which autonomously orchestrate perception tools to actively collect evidence, achieve strong performance, but it remains unclear whether active perception from both audio and visual modalities depends on broad specialized toolsets, especially audio or visual modality-specific tools. Such systems may also introduce long execution trajectories and substantial inference cost. We investigate whether comparable performance can be retained with a compact workflow exposing only essential perceptual capabilities. Starting from the specialized-tool OmniAgent, we conduct staged controlled experiments that prune the toolset and progressively consolidate modality-specific tools into omni-modal tools, motivating a two-tool agent comprising only Omni-modal captioning and Omni-modal QA. Across three widely used AVQA benchmarks, our compact agent achieves comparable or better accuracy than the specialized-tool agent while reducing inference cost by around 70%.
