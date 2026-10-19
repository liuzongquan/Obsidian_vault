---
title: "Self-Evolving Agents Can Repair Failures but Struggle to Generalize from Them"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22984"
tags: ["自进化Agent", "失败学习", "CFOE"]
---

# Self-Evolving Agents Can Repair Failures but Struggle to Generalize from Them

论文研究仅从失败中自进化的Agent，发现可修复已见失败但难泛化到新任务。

[阅读原文](https://arxiv.org/abs/2610.22984)

## 内容

arXiv:2610.22984v1 Announce Type: new
Abstract: Experience-driven self-evolution offers a promising path for large language model (LLM) agents to continually improve through interaction. Yet existing approaches often rely on successful trajectories or external evaluation signals, leaving unclear whether agents can evolve when such positive anchors are unavailable. We study this question through Cold-Start Failure-Only Evolution (CFOE), where agents start without accumulated experience and learn only from failed interactions without privileged guidance. Across three self-evolving paradigms, multiple LLM backbones, and four interactive environments, we uncover a consistent repair-generalization gap: failure-derived experience can help repair previously failed tasks, but rarely yields sustained improvements on unseen tasks. Further analysis shows that agents often misinterpret failures, while even verified-correct experience remains difficult to transfer. Relaxing CFOE reveals that verifier feedback and additional interaction provide limited gains, whereas successful trajectories substantially improve transfer. These findings suggest that current self-evolving agents are better at repairing observed failures than building generalizable capabilities from failure.
