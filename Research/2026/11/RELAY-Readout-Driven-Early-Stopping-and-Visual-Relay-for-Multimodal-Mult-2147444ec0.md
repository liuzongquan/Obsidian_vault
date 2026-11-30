---
title: "RELAY: Readout-Driven Early Stopping and Visual Relay for Multimodal Multi-Agent Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37149"
tags: ["RELAY", "多智能体推理", "早停"]
---

# RELAY: Readout-Driven Early Stopping and Visual Relay for Multimodal Multi-Agent Reasoning

提出免训练的RELAY框架，用读出置信度早停并在不确定时重置上下文、只传递裁剪图像区域，准确率提升3.1-3.4%且token降24-39%。

[阅读原文](https://arxiv.org/abs/2611.37149)

## 内容

arXiv:2611.37149v1 Announce Type: new
Abstract: Multi-agent collaboration has become an effective test-time paradigm for complex reasoning in vision-language models (VLMs), yet existing methods execute a fixed chain of agents on every input regardless of question difficulty. On easy multimodal questions, running additional agents causes overthinking and wastes tokens; on hard questions, passing unfinished flawed reasoning text across agents accumulates and propagates early visual errors. To overcome both limitations, we propose RELAY (Readout-Driven Early Stopping and Visual Relay), a simple, training-free early-stopping framework for multimodal multi-agent reasoning based on two core designs. First, we introduce Readout-Driven Early Stopping: while the initial agent is reasoning, we periodically read out its tentative answer and stop generation early once the prediction stabilizes with high confidence. Second, we design Context-Reset Visual Relay: when early readouts fail to stabilize with high confidence, we stop the initial agent early and reset the context by discarding its unfinished reasoning text. We then crop task-relevant image regions and pass only the visual information to a verification agent to re-evaluate the question in a clean context. Coupling these two designs saves tokens on easy questions and prevents error propagation on hard ones. Across MMStar, MathVista, and WeMath on Qwen3-VL-8B and 4B, RELAY improves accuracy by 3.1% and 3.4% over LatentMAS, reduces token cost by 24%-39%, and accelerates inference by 1.6x, while generalizing to text-based tasks without performance degradation.
