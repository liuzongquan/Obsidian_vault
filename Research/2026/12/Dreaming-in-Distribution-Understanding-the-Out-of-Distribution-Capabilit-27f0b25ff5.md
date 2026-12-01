---
title: "Dreaming in Distribution: Understanding the Out-of-Distribution Capabilities of Video Generation Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38491"
tags: ["VeWomOOD", "视频生成", "分布外能力"]
---

# Dreaming in Distribution: Understanding the Out-of-Distribution Capabilities of Video Generation Models

构建1,487条无意动作视频数据集，评估视频生成模型在物理线索下的分布外续写能力并提出评测协议。

[阅读原文](https://arxiv.org/abs/2611.38491)

## 内容

arXiv:2611.38491v1 Announce Type: new
Abstract: Video Generation Models (VGMs) synthesize visually plausible motion, yet it remains unclear whether they can accurately continue an observed scene when impending physical cues point toward an unintentional action rather than a routine activity. To this end, we introduce the VeWomOOD Dataset, comprising 1,487 Point of No Return (PNR) frame-annotated videos of real-world unintentional actions. Leveraging this dataset, we systematically evaluate frozen VGMs along two inference-time axes: (1) Denoising Trajectory Steering, in which our proposed training-free module combines enhanced versions of two existing inference-time video generation methods with a novel cross-chunk memory component, MemAlignTTO; and (2) Prompt Conditioning, in which an agentic planning-and-verification framework infers hierarchical MLLM semantic guidance from pre-PNR context. Furthermore, we propose an evaluation framework called VeWomEval that includes (a) a human-annotated dataset (VeWomEval Dataset) for cross-verification with MLLM judges, and (b) a unified tool and skill design (VeWomEval Protocol) for an MLLM judge to select perception evidence and understand generated videos clearly. We make an interesting observation that VGMs without semantic guidance cleverly alter scene dynamics toward routine actions, whereas explicit pre-PNR semantic guidance steers continuations closer to the recorded unintentional actions.
