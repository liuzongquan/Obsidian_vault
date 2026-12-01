---
title: "Steering Out of the Loop: Does Weight-Space Programming Add Reasoning Ability?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38097"
tags: ["权重空间编程", "推理能力", "解码可达性"]
---

# Steering Out of the Loop: Does Weight-Space Programming Add Reasoning Ability?

审计Qwen3.5-0.8B权重编辑带来的MATH-500提升40.2点，发现其中93%可由关闭思考解码恢复。

[阅读原文](https://arxiv.org/abs/2611.38097)

## 内容

arXiv:2611.38097v1 Announce Type: cross
Abstract: Accuracy gains in reasoning can come from releasing ability a model already has or from adding problems it can newly solve; for the headline edit of weight-space programming, we find mostly release. For looping reasoning models, we introduce the beyond-reach test: it estimates the unedited model's empirical reach under eight decoding fixes and reads correct answers beyond that reach against decoding-only references, fine-tunes on the model's own answers and a distilled positive control. In the audited edit, an AI agent changed 0.016% of Qwen3.5-0.8B's weights, raising MATH-500 accuracy by a reported 40.2 points. Disabling thinking alone recovers 93% of the gain we reproduce, and nearly all of the edit's correct answers on always-looping problems lie within the decoding reach, as do the controls'. Matched on finished samples, the unedited model with thinking off solves more problems beyond reach than the edit on MATH-500 and GSM8K. The test detects distillation on GSM8K but only bounds additions on MATH-500 and MMLU-Pro math. What the edit keeps is single-sample reliability, which voting over thinking-off samples at no more tokens matches or exceeds on MATH-500 and GSM8K. Before crediting a weight edit with new reasoning ability, count its correct answers beyond the decoding reach.
