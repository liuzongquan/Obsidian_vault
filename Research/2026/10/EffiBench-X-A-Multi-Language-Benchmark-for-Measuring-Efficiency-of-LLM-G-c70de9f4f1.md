---
title: "EffiBench-X: A Multi-Language Benchmark for Measuring Efficiency of LLM-Generated Code"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2505.13004"
tags: ["EffiBench-X", "代码效率", "多语言基准"]
---

# EffiBench-X: A Multi-Language Benchmark for Measuring Efficiency of LLM-Generated Code

提出首个多语言代码效率基准EffiBench-X，覆盖6种语言，最高效的Qwen3-32B仅达人类效率约62%。

[阅读原文](https://arxiv.org/abs/2505.13004)

## 内容

arXiv:2505.13004v2 Announce Type: replace
Abstract: Existing code generation benchmarks primarily evaluate functional correctness, with limited focus on code efficiency and often restricted to a single language like Python. To address this gap, we introduce EffiBench-X, the first multi-language benchmark designed to measure the efficiency of LLM-generated code. EffiBench-X supports Python, C++, Java, JavaScript, Ruby, and Golang. It comprises competitive programming tasks with human-expert solutions as efficiency baselines. Evaluating state-of-the-art LLMs on EffiBench-X reveals that while models generate functionally correct code, they consistently underperform human experts in efficiency. Even the most efficient LLM-generated solutions (Qwen3-32B) achieve only around \textbf{62\%} of human efficiency on average, with significant language-specific variations. LLMs show better efficiency in Python, Ruby, and JavaScript than in Java, C++, and Golang. For instance, DeepSeek-R1's Python code is significantly more efficient than its Java code. These results highlight the critical need for research into LLM optimization techniques to improve code efficiency across diverse languages. The dataset and evaluation infrastructure are submitted and available at https://github.com/EffiBench/EffiBench-X.git and https://huggingface.co/datasets/EffiBench/effibench-x.
