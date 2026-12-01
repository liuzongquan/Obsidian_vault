---
title: "When Visual Critique Helps and Hurts: Structured Feedback for Scientific Plot Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38442"
tags: ["科学绘图", "视觉批评", "代码生成"]
---

# When Visual Critique Helps and Hurts: Structured Feedback for Scientific Plot Generation

用先描述图再转修复指令的结构化批评者，在三个骨干上提升绘图评分，但已较优图易被过度修改。

[阅读原文](https://arxiv.org/abs/2611.38442)

## 内容

arXiv:2611.38442v1 Announce Type: cross
Abstract: Scientific visualization is a demanding setting for code-generating agents: a plotting program may execute correctly while the rendered figure still violates the user's intended chart type, visual encoding, layout, or annotations. We reproduce a MatPlotAgent-style pipeline on MatPlotBench and study whether its visual feedback stage can be made more explicit. Inspired by text-space visual imagination, we replace free-form visual critique with a structured critic that first describes the current figure and then converts the diagnosis into code repair instructions. We evaluate direct generation, zero-shot chain-of-thought, the reproduced agent pipeline, and the structured critic under both reference-based and query-conditioned rubric evaluators. The structured critic raises mean rubric scores across three backbones, although only the Gemini 3 Flash gain has a full-benchmark bootstrap interval excluding zero. Bucketed and case-level analyses show that gains concentrate on low-scoring or structurally flawed cases, while already strong figures are vulnerable to over-editing. The evidence points to visual critique that is explicit and calibrated.
