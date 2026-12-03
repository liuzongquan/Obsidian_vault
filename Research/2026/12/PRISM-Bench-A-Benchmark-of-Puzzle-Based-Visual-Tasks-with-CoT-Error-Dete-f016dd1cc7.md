---
title: "PRISM-Bench: A Benchmark of Puzzle-Based Visual Tasks with CoT Error Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.23594"
tags: ["PRISM-Bench", "CoT错误检测", "多模态推理"]
---

# PRISM-Bench: A Benchmark of Puzzle-Based Visual Tasks with CoT Error Detection

提出PRISM-Bench拼图视觉基准，要求模型在含单步错误的思维链中定位首个错误步骤，揭示MLLM流畅生成与忠实推理间的差距。

[阅读原文](https://arxiv.org/abs/2510.23594)

## 内容

arXiv:2510.23594v5 Announce Type: replace
Abstract: Multimodal large language models (MLLMs) have achieved remarkable progress on vision-language tasks, yet their reasoning processes remain sometimes unreliable. We introduce PRISM-Bench, a benchmark of puzzle-based visual challenges designed to evaluate not only whether models can solve problems, but how their reasoning unfolds. Unlike prior evaluations that measure only final-answer accuracy, PRISM-Bench introduces a diagnostic task: given a visual puzzle and a step-by-step chain-of-thought (CoT) containing exactly one error, models must identify the first incorrect step. This setting enables fine-grained assessment of logical consistency, error detection, and visual reasoning. The puzzles in PRISM-Bench require multi-step symbolic, geometric, and analogical reasoning, resisting shortcuts based on superficial pattern matching. Evaluations across state-of-the-art MLLMs reveal a persistent gap between fluent generation and faithful reasoning: models that produce plausible CoTs often fail to locate simple logical faults. By disentangling answer generation from reasoning verification, PRISM-Bench offers a sharper lens on multimodal reasoning competence and underscores the need for diagnostic evaluation protocols in the development of trustworthy MLLMs.
