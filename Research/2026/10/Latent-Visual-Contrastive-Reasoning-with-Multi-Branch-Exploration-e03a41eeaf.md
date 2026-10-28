---
title: "Latent Visual Contrastive Reasoning with Multi-Branch Exploration"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36809"
tags: ["潜在视觉推理", "对比对齐", "多分支探索"]
---

# Latent Visual Contrastive Reasoning with Multi-Branch Exploration

提出潜在视觉对比推理框架，在图像token上生成多个问题条件分支并用证据标注做软对比对齐，3B与7B规模均优于基线。

[阅读原文](https://arxiv.org/abs/2610.36809)

## 内容

arXiv:2610.36809v1 Announce Type: cross
Abstract: Multimodal large language models have made substantial progress in visual question answering, but complex visual reasoning often requires locating and comparing multiple pieces of question-relevant visual evidence. Existing methods that move intermediate reasoning into the visual latent space usually follow a single linear reasoning trajectory, which can be limiting when multiple visual hypotheses or competing evidence regions are relevant. We propose Latent Visual Contrastive Reasoning, a branch-aware latent reasoning framework that generates multiple question-conditioned latent visual branches as soft hypotheses over image tokens. To train these branches, our method uses bounding-box evidence annotations to build target evidence representations and introduces a soft contrastive branch-evidence alignment objective. This objective encourages evidence-relevant branches to align with annotated visual regions while contrasting them against negative evidence. We instantiate our method on Qwen2.5-VL backbones and train it with standard supervised fine-tuning. Experiments on perception-intensive visual reasoning benchmarks show that the proposed method achieves overall improvements over the corresponding backbone and single-path latent reasoning baselines at both 3B and 7B scales.
