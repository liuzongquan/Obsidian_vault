---
title: "Beyond Single-shot Writing: Deep Research Agents are Unreliable at Multi-turn Report Revision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.13217"
tags: ["Mr Dre", "研究Agent", "多轮改稿"]
---

# Beyond Single-shot Writing: Deep Research Agents are Unreliable at Multi-turn Report Revision

提出Mr Dre评测集，将多轮报告修订列为深度研究Agent新评测轴，发现Agent会回退16-28%已覆盖内容。

[阅读原文](https://arxiv.org/abs/2601.13217)

## 内容

arXiv:2601.13217v2 Announce Type: replace-cross
Abstract: Existing benchmarks for Deep Research Agents (DRAs) treat report generation as a single-shot writing task, which fundamentally diverges from how human researchers iteratively draft and revise reports via self-reflection or peer feedback. Whether DRAs can reliably revise reports with user feedback remains unexplored. We introduce Mr Dre, an evaluation suite that establishes multi-turn report revision as a new evaluation axis for DRAs. Mr Dre consists of (1) a unified long-form report evaluation protocol spanning comprehensiveness, factuality, and presentation, and (2) a human-verified feedback simulation pipeline for multi-turn revision. Our analysis of five diverse DRAs reveals a critical limitation: while agents can address most user feedback, they also regress on 16-28% of previously covered content and citation quality. Over multiple revision turns, even the best-performing agents leave significant headroom, as they continue to disrupt content outside the feedback's scope and fail to preserve earlier edits. We further show that these issues are not easily resolvable through inference-time fixes such as prompt engineering and a dedicated subagent for report revision.
