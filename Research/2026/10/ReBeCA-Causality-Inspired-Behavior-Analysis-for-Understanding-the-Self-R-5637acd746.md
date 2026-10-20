---
title: "ReBeCA: Causality-Inspired Behavior Analysis for Understanding the Self-Reflection of Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.06373"
tags: ["ReBeCA", "自我反思", "因果分析"]
---

# ReBeCA: Causality-Inspired Behavior Analysis for Understanding the Self-Reflection of Language Models

提出ReBeCA从agent轨迹归纳反思行为并做因果发现，在Qwen3自反思实验中定位有效行为并验证。

[阅读原文](https://arxiv.org/abs/2602.06373)

## 内容

arXiv:2602.06373v4 Announce Type: replace
Abstract: Self-reflection is a basic self-improvement skill of language agents, yet it does not reliably improve their outputs, where the underlying behavioral mechanism remains opaque. We introduce \*\*ReBeCA\*\* (self-\*\*Re\*\*flection \*\*Be\*\*havior explained through \*\*C\*\*ausality-inspired \*\*A\*\*nalysis), a framework for identifying and validating outcome-relevant reflective behaviors from recorded trajectories. ReBeCA uses \*\*reflective codes\*\*, an inductive coding schema, to represent each trajectory as a sequence of reflective behaviors. It learns dependencies among these behaviors and the outcome with causal discovery, selects the behaviors that best predict the outcome of held-out trajectories, and tests them for consistency across data subsets and by prompt-based steering. In a controlled case study of four Qwen3 models under fixed-round Self-Refine on mathematical reasoning and translation, ReBeCA identifies compact, round-specific behavioral sets with superior held-out predictive fit and uses prompt-based steering on unseen problems to reveal how individual and combined behavioral directives affect performance (Holm-adjusted $p = .020$ on Qwen3-4B). ReBeCA offers a reusable framework that turns agent trajectories into interpretable, verifiable behavioral hypotheses without requiring model internals or preselecting the behaviors to test.
