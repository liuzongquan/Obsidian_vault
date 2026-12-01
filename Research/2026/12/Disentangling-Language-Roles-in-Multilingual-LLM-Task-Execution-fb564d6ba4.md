---
title: "Disentangling Language Roles in Multilingual LLM Task Execution"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.27649"
tags: ["MTM-Bench", "多语言", "语言角色"]
---

# Disentangling Language Roles in Multilingual LLM Task Execution

提出MTM-Bench，用指令/内容/回答语言27种组合评测20个模型，发现回答语言角色是性能退化主因。

[阅读原文](https://arxiv.org/abs/2605.27649)

## 内容

arXiv:2605.27649v2 Announce Type: replace
Abstract: Multilingual LLMs are increasingly used when instruction, source content, and required response languages do not coincide. Existing benchmarks cover multilingual instruction following, but rarely isolate these three roles within a fully crossed design. We introduce MTM-Bench, a controlled benchmark for language-conditioned task execution in which each instance is defined by a triplet $(L\_{\text{instr}}, L\_{\text{content}}, L\_{\text{resp}})$. Across English, Spanish, and Chinese, MTM-Bench enumerates all 27 triplets and contains 2,430 instances per model across semantic reversal, final-state extraction, and language purity with update realization. We evaluate 20 frontier and open-weight LLMs using decomposed metrics for semantic correctness, target-language adherence, constraint satisfaction, contamination ratio, and joint success, with scoring validated by a targeted human audit. The fully crossed design shows that degradation is organized by the role a language occupies, not by mismatch count alone. The response-language role is the dominant axis of variation, while response-only and full-mismatch settings exhibit similar performance despite different mismatch counts. Task families fail through distinct channels, showing that semantic correctness alone does not capture reliable multilingual task execution.
