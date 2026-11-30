---
title: "MMPact: Autonomous Multimodal Context Compaction for LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36644"
tags: ["MMPact", "多模态压缩", "Agent上下文"]
---

# MMPact: Autonomous Multimodal Context Compaction for LLM Agents

提出MMPact让LLM自主决定多模态上下文压缩保留何种信息，并发布TraVQA基准衡量信息留存。

[阅读原文](https://arxiv.org/abs/2611.36644)

## 内容

arXiv:2611.36644v1 Announce Type: new
Abstract: LLM agents rely on context compaction to condense accumulating interaction trajectories into concise summaries for continued task execution within context limits. For multimodal agents, however, text-only summaries may discard visual details that are difficult to describe or whose relevance to follow-up tasks is not yet known. Retaining images with text can preserve these details, but requires deciding which images to retain and how to compress them within a limited token budget. In this paper, we propose MMPact, a Multi-Modal comPaction method that enables an LLM to autonomously decide what information to retain and how to represent it under a given token budget. To systematically evaluate the effectiveness of multimodal compaction, we further introduce TraVQA, a trajectory-based visual QA benchmark that measures information retention for current and follow-up tasks, with all evaluation questions hidden during compaction. Experiments show that MMPact adapts its modality choices and image compression to the budget, favoring text-only summaries under tight budgets and retaining more images with less downscaling under larger budgets. At the comprehensive budget level, MMPact improves follow-up QA accuracy over text-only summaries by up to 7.69% with Qwen3.8-Flash-Next and 5.53% with Qwen3.8-27B, while reducing multimodal summary tokens. Our code is available at https://github.com/UCSB-NLP-Chang/MMPact.
