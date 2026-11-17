---
title: "Evaluating the Robustness of Fact-Checking LLMs on Multilingual Evidence"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18623"
tags: ["事实核查", "多语言", "鲁棒性"]
---

# Evaluating the Robustness of Fact-Checking LLMs on Multilingual Evidence

论文构建四语事实核查证据集并施加污染，误导编辑使Llama 3.1 8B英文准确率从80%降至16.84%。

[阅读原文](https://arxiv.org/abs/2611.18623)

## 内容

arXiv:2611.18623v1 Announce Type: new
Abstract: Automated fact-checking benchmarks typically pair claims with clean, curated evidence in high-resource languages, but real-world evidence is often incomplete, misleading, or written in a language where models are weaker. We evaluate the robustness of fact-checking LLMs for different languages. Building on EuroVerdict, we construct gold evidence sets for 190 claims in each of English, German, Greek, and Romanian, then apply four corruption strategies at two severity levels. We test LLMs on a set of claims, providing them with evidence from the sets above. A rubric-based LLM-as-a-judge scores reasoning quality. Verdict accuracy proves highly sensitive to both factors: Misleading edit cut Llama 3.1 8B's English accuracy from 80.00% to 16.84%, and losses widen as language resource level decreases. Machine-translating Greek and Romanian claims into English recovers much, but not all, of the low-resource gap. Judge scores decline more slowly than accuracy, suggesting that automated reasoning evaluation underestimates degradation. These results caution against deploying LLM fact-checkers on noisy multilingual evidence, and we release our evidence datasets and evaluation code to support future work.
