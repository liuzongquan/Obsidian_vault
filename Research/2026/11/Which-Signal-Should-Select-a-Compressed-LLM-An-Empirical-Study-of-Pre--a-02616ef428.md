---
title: "Which Signal Should Select a Compressed LLM? An Empirical Study of Pre- and Post-Recovery Selection in Block-Replacement Search"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35558"
tags: ["块替换压缩", "选择信号", "LLM压缩"]
---

# Which Signal Should Select a Compressed LLM? An Empirical Study of Pre- and Post-Recovery Selection in Block-Replacement Search

实证比较块替换压缩中恢复前/后的候选选择信号，发现搜索所优化的校准KL对强候选排序不优于随机。

[阅读原文](https://arxiv.org/abs/2611.35558)

## 内容

arXiv:2611.35558v1 Announce Type: new
Abstract: Block-replacement compression of large language models distils cheaper replacements for every layer, searches for the combination that minimises a distillation objective measured before recovery, and then recovers the chosen model by fine-tuning. Within one pool of block-replacement candidates and a fixed recovery budget, we compare several selection signals, measured before and after a short recovery, with the candidates' downstream accuracy after full recovery. On Qwen2.5-1.5B (full fine-tuning and LoRA) and Qwen2.5-3B (LoRA), with nine kinds of searched structure at three latency budgets and task examples held out from every selection, the mean calibration KL that the search optimises is not significantly better than chance at ordering the strong candidates. On the 1.5B model, signals measured closer to the task decisions rank better, and zero-shot accuracy before recovery already orders the candidates; on the 3B model none of the pre-specified pre-recovery signals does. After 100 of the 2,000 recovery steps, zero-shot accuracy on held-out examples has the highest point estimate of ranking accuracy in all three settings, above the divergence and the training loss. An exploratory statistic, the concentration of the pre-recovery divergence on few tokens, also predicts the ranking and awaits independent confirmation. A surrogate corrected for compounding lowers the pre-recovery objective without improving the recovered model.
