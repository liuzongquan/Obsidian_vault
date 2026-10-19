---
title: "Competence-Based Evaluation of Logical Reasoning in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22894"
tags: ["能力评估", "逻辑推理", "CBE"]
---

# Competence-Based Evaluation of Logical Reasoning in Large Language Models

论文提出能力本位评估CBE，用参数化生成测试LLM逻辑能力泛化。

[阅读原文](https://arxiv.org/abs/2610.22894)

## 内容

arXiv:2610.22894v1 Announce Type: new
Abstract: Recent advances in large language models (LLMs) have brought impressive performance across diverse tasks; however, shortcomings remain in logical reasoning, including inconsistencies under linguistic variation. To improve the reasoning capacity of LLMs, we must be able to accurately measure their reasoning capacity. Current benchmarks primarily report single accuracy numbers on selected reasoning tasks. Such a performance-based evaluation methodology says little about a model's generalization capacity in reasoning. To address this limitation, we argue for a different evaluation paradigm, called competence-based evaluation (CBE), which tests whether models reliably apply the same competence across a family of problems. A parameterized generator scales complexity while keeping the required competence fixed, and matched answer-preserving presentations test correctness beyond one formulation. We instantiate CBE on elementary ordering tasks, scaling input size while varying presentations of the same ordering rule. Across six GPT and Qwen models, performance is reasonably good over bounded complexity ranges, but even strong models fail the competence condition across the tested family. Chain-of-thought and GRPO extend strong performance without resolving all tested failures; supervised LoRA shows little held-out transfer. CBE provides diagnostic profiles and an evaluation protocol that can grow with future models.
