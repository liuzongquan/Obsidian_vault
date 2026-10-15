---
title: "AdaVDR: Adaptive Tool Use and Reflection for Video Deep Research"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.25559"
tags: ["AdaVDR", "视频深度研究", "自适应工具使用"]
---

# AdaVDR: Adaptive Tool Use and Reflection for Video Deep Research

论文提出AdaVDR，通过自适应工具使用与反思及NASA-GRPO训练，在视频深度研究基准上比基座模型提升15.2个百分点。

[阅读原文](https://arxiv.org/abs/2608.25559)

## 内容

arXiv:2608.25559v2 Announce Type: replace
Abstract: Video deep research aims to answer questions by jointly understanding video content and retrieving external knowledge from the open Web. However, these tasks often require diverse and multi-step tool-use trajectories, which may lead to unnecessary video tool calls, incurring additional costs and failure risk. In this paper, we propose AdaVDR, an adaptive video deep research agent with adaptive tool use and reflection, which selects tools based on task and model capabilities while backtracking when needed. To this end, we develop a data construction pipeline that builds adaptive tool-use trajectories according to task types and model capabilities. Specifically, we construct QA pairs that require both video and external information, and organize the information acquisition processes into task-specific tool-use trajectories. We then apply model-conditioned tool necessity filtering to remove tools that can be bypassed using video understanding and internal knowledge of the model. Based on this pipeline, we construct a training dataset with adaptive trajectories and perform SFT on them to initialize these capabilities of AdaVDR. To further improve adaptive capabilities, we propose NASA-GRPO, a necessity-aware segment-guided credit assignment method, which evaluates segment-guided evidence contribution and tool necessity to construct normalized tool-level rewards. We also construct VDR-EE, a benchmark built using the proposed pipeline. Experiments show that AdaVDR outperforms the base model by 15.20 and 29.00 percentage points on VDR-EE and the existing VideoDR, respectively, demonstrating its superiority.
