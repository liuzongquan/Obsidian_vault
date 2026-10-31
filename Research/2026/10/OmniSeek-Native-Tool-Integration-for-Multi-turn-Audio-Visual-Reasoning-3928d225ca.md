---
title: "OmniSeek: Native Tool Integration for Multi-turn Audio-Visual Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.02181"
tags: ["OmniSeek", "音视频推理", "工具调用"]
---

# OmniSeek: Native Tool Integration for Multi-turn Audio-Visual Reasoning

提出OmniSeek让全模态LLM多轮主动调用工具检索音视频证据，并用强化学习优化推理。

[阅读原文](https://arxiv.org/abs/2610.02181)

## 内容

arXiv:2610.02181v3 Announce Type: replace
Abstract: We present OmniSeek, an agentic framework that transforms an Omni Large Language Model (Omni-LLM) into an active, multi-turn reasoning agent with native tool use. Rather than passively processing an entire audio-visual sequence in a single forward pass, OmniSeek makes evidence acquisition part of the reasoning process: it dynamically decides whether to look or listen, and over which temporal window, to retrieve sparse but critical evidence across different modalities within long contexts. Through an iterative multi-turn protocol, the retrieved raw audio or visual segments are appended back into the context to support subsequent reasoning. To cold-start this capability, we build a data engine that synthesizes OmniTraj-170K, a corpus of multi-hop Chain-of-Thought trajectories with interleaved audio and visual evidence. We first supervise the model on these trajectories to instill multi-turn tool-use behavior, and then further optimize the policy via a two-stage reinforcement learning with verifiable rewards. Moreover, we introduce an Audio-Visual Necessity objective that explicitly rewards successful trajectories whose reasoning depends on both modalities, discouraging single-modality shortcuts. Extensive experiments across a wide range of benchmarks demonstrate that OmniSeek learns adaptive cross-modal evidence seeking and consistently improves audio-visual reasoning performance.
