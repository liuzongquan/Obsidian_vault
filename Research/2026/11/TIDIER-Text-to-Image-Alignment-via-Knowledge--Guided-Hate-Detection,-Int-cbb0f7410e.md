---
title: "TIDIER: Text-to-Image Alignment via Knowledge- Guided Hate Detection, InterprEtation, and Repair"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35485"
tags: ["TIDIER", "文生图安全", "知识图谱"]
---

# TIDIER: Text-to-Image Alignment via Knowledge- Guided Hate Detection, InterprEtation, and Repair

论文提出无需训练的TIDIER框架，用多模态知识图谱上的语义安全边界做提示修复与轨迹干预，提示毒性降65%、图像毒性降64%。

[阅读原文](https://arxiv.org/abs/2611.35485)

## 内容

arXiv:2611.35485v1 Announce Type: new
Abstract: Text-to-Image diffusion models are widely deployed but remain unsafe, generating hateful stereotypes, demographic bias, and dehumanizingcompositions under both adversarial and benign prompts. Existing safety methods rely on endpoint filtering or global trajectory steering overunstructured signals, leading to over-censorship, poor generalization, and failure on compositional harms. We instead introduce the Semantic Safety Margin (SSM), a structured similarity constraint over a Multimodal Knowledge Graph (MMKG) encoding harmful concepts, benign counterparts, and contextual relations. Building on this, we propose TIDIER, atraining-free framework with dual-space alignment: prompt-space repair and trajectory-space intervention. Open-World Concept Inference (OWCI) detects novel harmful semantics and proposes them for human-reviewed graphexpansion. Across four benchmarks (Detonate, I2P, T2I-Safety,T2I-RiskyPrompt), TIDIER reduces prompt-level toxicity by 65% and image toxicity by up to 64% while achieving a 9-10% relative gain in CLIP score.
