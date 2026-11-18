---
title: "NEGATE: Constrained Semantic Guidance for Linguistic Negation in Text-to-Video Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.06533"
tags: ["NEGATE", "否定语义", "文生视频"]
---

# NEGATE: Constrained Semantic Guidance for Linguistic Negation in Text-to-Video Diffusion

论文提出NEGATE，将语言否定建模为扩散语义引导的凸约束投影，无需重训练即可处理对象缺失与多重否定。

[阅读原文](https://arxiv.org/abs/2603.06533)

## 内容

arXiv:2603.06533v2 Announce Type: replace
Abstract: Negation is a fundamental linguistic operator, yet it remains inadequately modeled in vision-language generation systems. In this work, we present a formal treatment of linguistic negation in vision-language models by modeling it as a structured feasibility constraint on semantic guidance within diffusion dynamics. Rather than introducing heuristics or retraining model parameters, we reinterpret classifier-free guidance as defining a semantic update direction and enforce negation by projecting the update onto a convex constraint set derived from linguistic structure. This formulation provides a unified framework for handling diverse negation phenomena, including object absence, graded non-inversion semantics, multi-negation composition, and scope-sensitive disambiguation. Our approach is training-free, compatible with pretrained diffusion backbones, and defined on the classifier-free guidance update, which lets it operate over temporally evolving video trajectories. In addition, we introduce a structured negation-centric benchmark suite that isolates distinct linguistic failure modes in generative systems, to further research in this area. Experiments demonstrate that our method achieves robust negation compliance while preserving visual fidelity and structural coherence, moving the treatment of linguistic negation in generative vision-language models beyond representation-level evaluation.
