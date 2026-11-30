---
title: "The Resolution Blind Spot: How Proxy Metrics and LLM-as-a-Judge Mask Forgetting and Reject Pareto-Superior Models in Low-Resource 7B Fine-Tuning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37140"
tags: ["QLoRA微调", "LLM评审偏差", "灾难性遗忘"]
---

# The Resolution Blind Spot: How Proxy Metrics and LLM-as-a-Judge Mask Forgetting and Reject Pareto-Superior Models in Low-Resource 7B Fine-Tuning

审计7B中文领域微调流程，发现代理指标掩盖显著遗忘而位置对调LLM评审给出61:61平局，拒绝帕累托更优模型，并发布sft-audit工具。

[阅读原文](https://arxiv.org/abs/2611.37140)

## 内容

arXiv:2611.37140v1 Announce Type: new
Abstract: Practitioners adapting 7B-scale language models on consumer 8 GB GPUs routinely iterate through synthetic data generation, 4-bit QLoRA fine-tuning, and pairwise LLM-as-a-Judge evaluation. Through a forensic audit of a 10-checkpoint Chinese CS domain-adaptation pipeline (Qwen2.5-7B-Instruct) and a 24,170-chunk retrieval upgrade (bge-small to bge-large), we uncover a compound Resolution Blind Spot: (1) Open-ended proxies reward textbook style mimicry while masking statistically significant catastrophic forgetting on 1,359 uncontaminated objective CS/AI questions from C-Eval and CMMLU: all six chained r=8, effective-batch-1 adapters lose -2.43 to -3.75 percentage points (pp) vs. base (70.86% to 67.11%-68.43%, exact McNemar p <= 0.039; up to -12.3 pp on Computer Networks) and suffer up to -14.9 pp format-compliance drift. (2) Retraining fresh from base with r=16, effective batch 8, and a grounded LLM verification gate (2,794 verified pairs) completely eliminates forgetting (70.79% vs. base 70.86%, p=1.000; +2.87 pp over the deployed model, p=0.0084) and cuts prediction flips by 57% (230 to 99), yet a 144-item position-swapped LLM judge returns a 61:61 tie (p=1.000), causing rejection of the Pareto-superior model. (3) Exact binomial power analysis explains why: near model parity, position-flip rates climb from 11.8% to 21.5%, inflating the 80%-power MDE of N=144 to 13.1-13.7 pp (realistic +5 pp gains require N=983 prompts). (4) A parallel retrieval audit shows self-prefix testing falsely ranks bge-large -9.7 pp below bge-small, while 934 natural queries yield a null gap (p=0.5195) at 14.7x-15.9x compute cost. We release sft-audit, a lightweight CPU-only four-gate auditing toolkit.
