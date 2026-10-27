---
title: "VisualCoding: Learning Executable Skills for Reliable Visual Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14403"
tags: ["VisualCoding", "可执行技能", "视觉推理"]
---

# VisualCoding: Learning Executable Skills for Reliable Visual Reasoning

VisualCoding通过执行引导获取可复用视觉程序并直接复用其答案，Gemini-3.1-Pro平均准确率超最强基线4.45个点。

[阅读原文](https://arxiv.org/abs/2610.14403)

## 内容

arXiv:2610.14403v2 Announce Type: replace
Abstract: Learning reusable skills can improve visual reasoning agents, yet applying a skill still requires the agent to implement or invoke a procedure and produce the final answer. Errors and hallucinations at these steps can prevent acquired experience from translating into reliable single-run performance. We propose VisualCoding, which combines execution-guided acquisition of reusable visual programs with direct adoption of their answers on applicable inputs. Execution-Guided Program Acquisition composes visual primitives and additional code into family-level solvers, then iteratively tests and revises them on labeled training instances. Scope-Aware Direct Execution runs a retained solver and returns its valid in-scope answer. We evaluate VisualCoding on four models across four benchmarks spanning 69 task families. VisualCoding exceeds the strongest evaluated baseline in mean accuracy by 4.45 percentage points with Gemini-3.1-Pro and by 14.78 points when reusing the frozen Pro-acquired artifacts with Flash-Lite. Ablations support execution-guided acquisition and show that direct execution outperforms textual or callable reuse of the same programs. Code is available at https://github.com/jiaq-liu/VisualCoding.
