---
title: "EmbodiedHead: Real-Time Listening and Speaking Avatar for Conversational Agents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.17211"
tags: ["EmbodiedHead", "语音数字人", "实时对话"]
---

# EmbodiedHead: Real-Time Listening and Speaking Avatar for Conversational Agents

提出EmbodiedHead，用整流流DiT与可微渲染实现四步实时听说数字人。

[阅读原文](https://arxiv.org/abs/2604.17211)

## 内容

arXiv:2604.17211v2 Announce Type: replace
Abstract: We present EmbodiedHead, a speech-driven talking head framework that equips LLMs with real-time visual avatars for conversation. A practical embodied avatar must achieve real-time generation, unified listening-speaking behavior, and high rendered visual quality simultaneously. Our framework couples the first Rectified-Flow Diffusion Transformer (DiT) for this task with a differentiable renderer, enabling diverse, high-fidelity generation in as few as four sampling steps. Prior listening-speaking methods rely on dual-stream audio, introducing an interlocutor look-ahead dependency incompatible with causal user--LLM interaction. We instead adopt a single-stream interface with explicit per-frame listening-speaking state conditioning and a Streaming Audio Scheduler, suppressing spurious mouth motion during listening while enabling seamless turn-taking. A two-stage training scheme of coefficient-space pretraining and joint image-domain refinement further closes the gap between motion-level supervision and rendered quality. Extensive experiments demonstrate state-of-the-art visual quality and motion fidelity in both speaking and listening scenarios. Project page: https://vpx-ecnu.github.io/EmbodiedHead-Website/.
