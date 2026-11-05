---
title: "EviSeek: An Evidence-Centric Agentic Framework for Embodied Active Information Seeking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06434"
tags: ["EviSeek", "具身问答", "主动信息寻求"]
---

# EviSeek: An Evidence-Centric Agentic Framework for Embodied Active Information Seeking

论文提出免训练框架EviSeek把问题证据需求显式化为采集目标，ESI-Bench准确率提升7.1点。

[阅读原文](https://arxiv.org/abs/2611.06434)

## 内容

arXiv:2611.06434v1 Announce Type: new
Abstract: Active embodied question answering requires agents to acquire evidence through viewpoint changes and physical interaction. The central challenge is to avoid undirected interaction: taking plausible actions without specifying what evidence they should reveal for answering the question. Action plans and accumulated histories alone can leave the informational purpose of an interaction implicit. We introduce EviSeek, a training-free framework that makes question-derived evidence demands explicit acquisition objectives, linking observation-conditioned actions and selectively retained evidence to the information the agent seeks. On 3,436 ESI-Bench questions, EviSeek improves accuracy over the Single-model agent by 7.1 percentage points with Qwen3-VL-32B and 3.7 points with Gemini 3.1 Pro, while improving visual-support-weighted accuracy and reducing mean token usage. These findings support making the informational purpose of interaction explicit, with action selection and evidence retention organized around what the agent needs to learn to answer the question.
