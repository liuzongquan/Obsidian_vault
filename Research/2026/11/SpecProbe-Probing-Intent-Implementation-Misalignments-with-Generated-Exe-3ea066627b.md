---
title: "SpecProbe: Probing Intent-Implementation Misalignments with Generated Executable Postconditions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2507.10182"
tags: ["SpecProbe", "行为探针", "缺陷检测"]
---

# SpecProbe: Probing Intent-Implementation Misalignments with Generated Executable Postconditions

提出SpecProbe从文档生成可执行后置条件，7B模型在Defects4J发现80个历史缺陷。

[阅读原文](https://arxiv.org/abs/2507.10182)

## 内容

arXiv:2507.10182v2 Announce Type: replace-cross
Abstract: Ensuring that code faithfully reflects its documented intent is a fundamental challenge in software engineering, but the informal natural language specifications in real repositories cannot be automatically compiled into executable checks and run against implementations. We introduce behavioral probes: executable postconditions generated from natural language documentation, injected into programs, and checked during test execution to reveal where documented intent and implementation behavior align or diverge. We present SpecProbe, a repository-aware pipeline that generates behavioral probes and classifies each as non-executable, matched, or mismatched. A structured four-field schema (import, pre-ghost, post-ghost, condition) makes generated postconditions injectable and compilable in real repositories; reasoning supervised fine-tuning on $\sim$1.5K automatically curated examples enables a compact 7B model to generate probes without continued API access. On Defects4J, SpecProbe's 7B model achieves GPT-4o-comparable semantic consistency (Sem@1) at 141$\times$ lower inference cost. The pipeline reveals 80 of 726 historical bugs, and for 95% of them the original failing-test stack trace omits the method checked by the probe. On Python icontract generation, SpecProbe surpasses GPT-5-mini and GPT-o3, demonstrating transfer to a different language and contract format. These results show that behavioral probes complement failing-test stack traces with diagnostic evidence grounded in the selected method's documented intent.
