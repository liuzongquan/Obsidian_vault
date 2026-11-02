---
title: "RiskyPy: Toward Model-Calibrated Prompt Generation for Joint Security and Functionality Evaluation of LLM-Generated Code"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40735"
tags: ["代码安全", "提示生成", "CWE"]
---

# RiskyPy: Toward Model-Calibrated Prompt Generation for Joint Security and Functionality Evaluation of LLM-Generated Code

提出RiskyPy流水线，按模型能力校准生成联合评估安全与功能性的Python代码提示集，覆盖18类CWE共101条。

[阅读原文](https://arxiv.org/abs/2610.40735)

## 内容

arXiv:2610.40735v1 Announce Type: cross
Abstract: Evaluating approaches that improve the security of LLM code generation requires datasets that jointly assess security and functionality and remain adapted to the capabilities of the models being studied. However, existing benchmarks are costly to produce and are generally not calibrated to a chosen range of model capabilities. We introduce RiskyPy, an automated pipeline that generates security-oriented code-generation datasets calibrated to model proficiency using functionality and vulnerability canaries. We instantiate RiskyPy for Python using domains covering 18 CWEs from the 2025 CWE Top 25, producing 101 prompts. Experiments on Qwen3-4B and Seed-Coder-8B show that the generated tasks remain functionally accessible, with 57-72% of prompts yielding functional code, while only 5-10% of generations are free of Bandit findings, leaving room for joint evaluation of security and functionality of security improvement approaches.
