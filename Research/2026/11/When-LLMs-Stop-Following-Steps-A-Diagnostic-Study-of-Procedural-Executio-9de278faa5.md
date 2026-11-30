---
title: "When LLMs Stop Following Steps: A Diagnostic Study of Procedural Execution in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.00817"
tags: ["程序化执行", "步骤遗漏", "诊断基准"]
---

# When LLMs Stop Following Steps: A Diagnostic Study of Procedural Execution in Language Models

构建算术程序执行诊断基准，步骤从5步增至95步时首答准确率由63%降至20%。

[阅读原文](https://arxiv.org/abs/2605.00817)

## 内容

arXiv:2605.00817v5 Announce Type: replace
Abstract: Large language models (LLMs) often achieve strong performance on reasoning benchmarks, but final-answer accuracy alone does not show whether they faithfully execute the procedure specified in a prompt. We introduce a controlled diagnostic benchmark for arithmetic procedural execution, where models are given a step-wise arithmetic procedure and two numeric inputs, and must return the final computed value. Complexity is varied through procedure length and look-back dependencies over intermediate variables. Average first-answer accuracy drops from 63% on 5-step procedures to 20% on 95-step procedures. Generation-level analysis shows that failures often involve missing answers and under-executed traces, and, for models that show their steps, step-level verification shows that the share of correctly executed steps before the first error falls from 89% to 28%. These findings reveal a consistent decline in execution performance as arithmetic procedural complexity increases.
