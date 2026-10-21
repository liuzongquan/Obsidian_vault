---
title: "AudioScorer: Learning Question-Aware Token Relevance for Large Audio Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26258"
tags: ["AudioScorer", "音频Token", "剪枝"]
---

# AudioScorer: Learning Question-Aware Token Relevance for Large Audio Language Models

提出问题感知音频token评分器，10%保留率下在7/10任务达最佳或并列最佳。

[阅读原文](https://arxiv.org/abs/2610.26258)

## 内容

arXiv:2610.26258v1 Announce Type: cross
Abstract: Large Audio Language Models (LALMs) reason over speech, environmental sounds, music, and other acoustic information. However, their audio encoders produce dense token sequences that make long-form audio costly to process. Existing audio pruning methods reduce this cost using heuristics such as attention, representation similarity, or temporal sampling, but do not explicitly learn which tokens are most useful for a given question. We propose AudioScorer, a lightweight model that scores audio tokens according to the user question. It is trained by distilling the ranking of audio tokens under the frozen LALM's answer-gradient saliency, together with downstream answer supervision. Compared with other pruning methods, AudioScorer achieves the best or tied-best result at 10% token retention on 7 of 10 semantic and acoustic tasks, including speech recognition, emotion recognition, and audio-scene classification.
