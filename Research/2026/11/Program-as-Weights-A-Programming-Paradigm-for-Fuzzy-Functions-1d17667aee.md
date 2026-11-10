---
title: "Program-as-Weights: A Programming Paradigm for Fuzzy Functions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.02512"
tags: ["Program-as-Weights", "模糊函数", "Qwen3"]
---

# Program-as-Weights: A Programming Paradigm for Fuzzy Functions

提出将自然语言函数编译为适配器，0.6B解释器执行PAW程序匹配Qwen3-32B直接提示。

[阅读原文](https://arxiv.org/abs/2607.02512)

## 内容

arXiv:2607.02512v2 Announce Type: replace-cross
Abstract: Many everyday programming tasks resist clean rule-based implementation, such as alerting on important log lines, repairing malformed JSON, or ranking search results by intent, and are increasingly outsourced to large language model APIs at the cost of locality, reproducibility, and price. We propose fuzzy-function programming: compiling such a function from a natural-language specification into a compact, locally executable neural artifact. We instantiate this paradigm with Program-as-Weights (PAW), in which a 4B compiler trained on FuzzyBench, a 10M-example dataset we release, emits parameter-efficient adapters for a frozen, lightweight interpreter. A 0.6B Qwen3 interpreter executing PAW programs matches the performance of direct prompting of Qwen3-32B, while using roughly one fiftieth of the inference memory and running at 30 tokens/s on a MacBook M3. PAW reframes the foundation model from a per-input problem solver into a tool builder: invoked once per function definition, it produces a small reusable artifact whose subsequent calls per function application are cheap and offline.
