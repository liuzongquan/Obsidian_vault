---
title: "IndustryForge-27B: A Domain-Enhanced Multimodal Foundation Model for Industrial CAD"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.28050"
tags: ["工业CAD", "多模态模型", "Qwen3.5-VL"]
---

# IndustryForge-27B: A Domain-Enhanced Multimodal Foundation Model for Industrial CAD

基于Qwen3.5-VL-27B构建工业CAD多模态模型，四个CAD基准平均提升33.65个百分点。

[阅读原文](https://arxiv.org/abs/2607.28050)

## 内容

arXiv:2607.28050v2 Announce Type: replace
Abstract: Automating industrial CAD design and manufacturing places distinctive demands on multimodal foundation models: the model must see engineering drawings and 3D geometry screenshots, write correct parametric-modelling scripts and Windows COM API code, and cover the full range from single parts to assemblies. General-purpose multimodal models fall short on these tasks, while single-task fine-tuning is too narrow to support the diverse calls that upper-layer agents issue. We build IndustryForge-27B on top of Qwen3.5-VL-27B by curating and integrating six industrial-CAD sub-corpora totalling $\sim$52k multimodal samples---CAD Visual QA (CAD-VQA), parametric CAD code (text2cadquery), assembly-level CAD code (text2cadquery-assembly), and three COM sub-corpora for Inventor / SolidWorks (com\_2d / com\_3d / com\_assembly)---and training with a unified multi-task SFT recipe. Across four CAD-domain benchmarks IndustryForge-27B lifts the base model by $+33.65$~pp on average and outperforms the strong closed-source model GPT-5.4 on all four; across eleven general-capability benchmarks it retains, and slightly improves upon, the base model ($+1.56$~pp mean, no catastrophic forgetting). IndustryForge-27B will serve as the common substrate for downstream industrial-agent projects, providing a unified starting point for a full-stack industrial agent that spans from CAD design to industrial-software operation, from parts to assemblies, and from single-shot generation to closed-loop self-improvement. Huggingface model: https://huggingface.co/Nianchen/IndustryForge-27B
