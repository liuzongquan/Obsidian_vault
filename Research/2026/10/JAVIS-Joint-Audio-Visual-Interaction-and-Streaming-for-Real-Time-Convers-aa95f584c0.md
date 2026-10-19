---
title: "JAVIS: Joint Audio-Visual Interaction and Streaming for Real-Time Conversational Agents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22499"
tags: ["JAVIS", "音视频对话", "实时流式"]
---

# JAVIS: Joint Audio-Visual Interaction and Streaming for Real-Time Conversational Agents

提出端到端流式音视频对话框架JAVIS，由共享LLM与联合精炼头生成统一表征，初始延迟降低约200倍且唇同步更优。

[阅读原文](https://arxiv.org/abs/2610.22499)

## 内容

arXiv:2610.22499v1 Announce Type: new
Abstract: Human communication is inherently multimodal, conveying intent not only through linguistic and vocal cues but also through visual signals. However, existing conversational systems have mainly focused on text or speech, leaving out the visual feedback that is essential for natural interaction. In this paper, we propose JAVIS, an end-to-end streaming framework for real-time audio-visual conversational agents. Our key idea is to let the voice and the face speak from a single representation. On top of a shared LLM, a Joint Refined Head produces a unified audio-visual representation, which is fed into dedicated streaming branches for speech and face generation. This end-to-end design avoids intermediate bottlenecks, enabling real-time generation while keeping speech and face tightly synchronized. In addition, we present JAVIS-Syn, a 334-hour synthetic corpus designed to address the lack of expressive audio-visual dialogue data, covering emotionally rich multi-turn conversations and assistant-style exchanges. Experiments show that JAVIS achieves approximately 200$\times$ lower initial latency than a strong baseline, while outperforming baselines in lip synchronization and facial expression appropriateness.
