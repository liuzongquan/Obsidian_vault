---
title: "Minimum-Sufficient Decoding for Hallucination Mitigation in Audio-Visual LLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02269"
tags: ["MSD", "音视频LLM", "幻觉缓解"]
---

# Minimum-Sufficient Decoding for Hallucination Mitigation in Audio-Visual LLMs

提出免训练的最小充分解码MSD，按风险规则选择模态条件，音视频幻觉基准准确率提升最多12.2点。

[阅读原文](https://arxiv.org/abs/2612.02269)

## 内容

arXiv:2612.02269v1 Announce Type: new
Abstract: Audio-visual large language models answer every question under the joint audio-visual condition, even when the question is answerable from audio alone or from video alone. We characterize the resulting failure as a modality-condition mismatch: a condition broader than necessary admits surplus-modality interference, whereas a condition reduced too aggressively causes joint-relation loss. Because the two failures call for opposite interventions, a fixed conditioning policy cannot avoid both. We propose Minimum-Sufficient Decoding (MSD), a training-free framework that chooses the modality condition supplied to the final answer generation pass of a single frozen model. MSD first estimates a model-induced belief over the question's modality requirement, then applies an asymmetric risk rule that keeps the joint condition whenever reduction is judged unsafe. When reduction is admissible, MSD selects an approximately minimum-sufficient condition from audio-only, video-only, and joint candidates, and rejects audio-only choices that the backbone cannot support reliably. MSD adds no trainable parameters, never combines or edits answer token logits, and costs two constrained single-token passes on top of one ordinary generation pass. Across three frozen audio-visual backbones and two hallucination benchmarks, MSD raises overall accuracy over Full-AV decoding by up to 12.2 points on CMM and 9.2 points on AVHBench and outperforms the strongest inference-time baseline on every backbone-benchmark pair.
