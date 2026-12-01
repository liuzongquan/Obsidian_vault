---
title: "puma$\\cdot$ai: Poomsae Uncertainty-Aware Movement Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41375"
tags: ["puma·ai", "品势对齐", "不确定性建模"]
---

# puma$\cdot$ai: Poomsae Uncertainty-Aware Movement Alignment

提出跆拳道品势不确定性感知动作对齐方法，设计可审计片段与假设检验，实证尚待验证。

[阅读原文](https://arxiv.org/abs/2611.41375)

## 内容

arXiv:2611.41375v1 Announce Type: new
Abstract: Recognized Taekwondo Poomsae consists of prescribed forms whose ordered movements provide a natural reference for video analysis. A pose trajectory, however, can be ambiguous because of a missed track, an obscured joint, a segmentation error, or an ambiguity in how a performance aligns to the reference. We propose Poomsae Uncertainty-Aware Movement Alignment (puma$\cdot$ai), a shared video-analysis method with an expert-curated, versioned reference for each form. Movement-level edit alignment allows unmatched observed segments and unmatched reference occurrences. A set of near-optimal paths represents alternative alignments, and a separate visibility test determines whether the video supports a movement-level assessment. We derive an exact forward--backward test for individual edge support and bound its sensitivity to cost perturbations on a fixed edit graph. Exhaustive enumeration of an abstract example shows how a possible extra movement can be localized to an interval while its attribution to a particular segment remains ambiguous. The proposed evaluation starts with Taegeuk Il Jang and combines athlete-disjoint testing, a paired camera comparison, and a controlled reader study with qualified judges. The intended outputs are reviewable clips and auditable coaching or education prompts. The framework yields a testable hypothesis: at comparable decision coverage under matched observation conditions, retaining plausible alignments will reduce unsupported movement assertions relative to single-best alignment under the same evidence gate. The paper develops the formulation and proposed tests. Empirical performance and benefits to users remain to be measured.
