---
title: "DiffGround: Semantic Difference-Guided Zero-Shot Video Question Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25570"
tags: ["DiffGround", "零样本视频问答", "时序定位"]
---

# DiffGround: Semantic Difference-Guided Zero-Shot Video Question Grounding

提出动作驱动的零样本视频问题定位框架DiffGround，用语义差分细化恢复完整动作片段，在NExT-GQA与STAR上领先。

[阅读原文](https://arxiv.org/abs/2610.25570)

## 内容

arXiv:2610.25570v1 Announce Type: new
Abstract: Video Question Grounding (VideoQG) requires both accurate question answering and precise temporal localization. Existing supervised methods rely on costly temporal annotations, while existing zero-shot approaches are primarily designed for Video Question Answering (VQA) and are not optimized for temporal grounding. We propose DiffGround, an action-driven zero-shot framework built upon frozen Multimodal Large Language Models (MLLMs). Our framework first predicts an answer-relevant action cue that transforms the input question into an explicit semantic target for grounding. Action Cue converts a reasoningoriented question into an action-centric retrieval query. Guided by the action cue, a Vision-Language Model (VLM) efficiently selects informative keyframes for reasoning. Finally, we introduce Semantic Diff Refinement, a training-free temporal refinement method that exploits semantic differences between neighboring SigLIP2 embeddings to recover complete action segments from sparse predictions. Extensive experiments on NExT-GQA and STAR show that DiffGround consistently outperforms existing zero-shot and supervised methods, establishing a new state of the art for Video Question Grounding.
