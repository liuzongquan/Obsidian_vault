---
title: "Simplify, Agree, Distill: Label-Free Self-Distillation with Stepping Stones"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18916"
tags: ["STONE", "无标签自蒸馏", "数学推理"]
---

# Simplify, Agree, Distill: Label-Free Self-Distillation with Stepping Stones

提出STONE，把一致性搬到更简单的“垫脚石”问题上做无标签自蒸馏，Qwen3系列数学基准准确率最高。

[阅读原文](https://arxiv.org/abs/2611.18916)

## 内容

arXiv:2611.18916v1 Announce Type: cross
Abstract: Can a language model teach itself to reason without labels? On-policy self-distillation (OPSD) uses the model as its own teacher, but strengthens that teacher with a ground-truth solution. The natural label-free substitute, voting over the model's attempts, fails precisely on hard problems: attempts disagree, and their most common answer is often wrong. We propose STONE, a label-free alternative that moves agreement to easier related problems. The model writes these stepping stones, keeps those it solves consistently, and shows the teacher their worked solutions, with final answers removed; the student sees only the original problem. No step reads a label, and inference needs no extra context or model calls. Across five math benchmarks, the proposed method achieves the highest average accuracy for Qwen3-4B and Qwen3-8B in thinking mode. Without thinking mode, it gains 13.2 and 22.7 points, 2.5 and 2.7 times the gains of OPSD with ground-truth solutions.
