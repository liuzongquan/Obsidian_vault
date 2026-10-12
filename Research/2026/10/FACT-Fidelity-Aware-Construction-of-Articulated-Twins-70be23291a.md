---
title: "FACT: Fidelity-Aware Construction of Articulated Twins"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.37067"
tags: ["FACT", "关节物体", "仿真保真"]
---

# FACT: Fidelity-Aware Construction of Articulated Twins

提出FACT智能体框架，通过证据诊断修正循环构建高保真关节物体数字孪生，提升几何接触和动态保真度。

[阅读原文](https://arxiv.org/abs/2609.37067)

## 内容

arXiv:2609.37067v2 Announce Type: replace-cross
Abstract: Visually plausible articulated assets may still fail during contact interactions or exhibit inaccurate motion. We present FACT (Fidelity-Aware Construction of Articulated Twins), an agentic framework that progressively constructs articulated twins to improve geometry, contact, and dynamic fidelity. The agent drives an evidence--diagnosis--revision loop on a shared editable representation, selecting measurements and model edits using quantitative feedback, while numerical tools execute and validate the updates. It reconstructs editable articulated geometry from images through feature planning, targeted measurements, and diagnostic refinement. On this reference, it repairs collision proxies through task-aware local repartitioning before fidelity-constrained compression. Finally, it constructs response models from passive-response videos, using simulation residuals to guide model revision and constrained physical parameter fitting. Experiments show that FACT improves geometric reconstruction over baselines, enables more reliable interaction with simpler collision proxies, and better reproduces held-out physical responses than direct parameter inference.
