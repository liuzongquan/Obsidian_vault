---
title: "Rethinking the Role of Tool Graph Memory in Multi-Turn Tool Use"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21571"
tags: ["工具图记忆", "多轮工具调用", "文本洞察"]
---

# Rethinking the Role of Tool Graph Memory in Multi-Turn Tool Use

论文评估工具图记忆，发现其收益多来自额外计算，改存文本洞察更有效且几乎无额外调用。

[阅读原文](https://arxiv.org/abs/2610.21571)

## 内容

arXiv:2610.21571v1 Announce Type: cross
Abstract: Large language model (LLM) agents solve complex tasks by calling external tools over multiple turns. Recent work has proposed tool graph memory, which stores past experience as tool transitions to guide subsequent selection. However, it remains unclear whether this component consistently improves agents' tool use or undermines it. We evaluate tool graph memory on nine models and two benchmarks, finding that it seldom improves significantly over baselines, and that its gains, where present, cost over twice the LLM calls. The memory's guidance is often incorrect, and random or no guidance retains most of the gain, implying that the benefit stems from extra computation rather than the memory itself. Moreover, even with the correct next tool suggested, many failures remain, such as giving up without a tool call. Storing the same experience instead as textual insights outperforms tool graph memory with almost no extra LLM calls. This suggests that memory serves better as a soft prior than as a prescription of the next tool, leading to a more effective and generalizable solution.
