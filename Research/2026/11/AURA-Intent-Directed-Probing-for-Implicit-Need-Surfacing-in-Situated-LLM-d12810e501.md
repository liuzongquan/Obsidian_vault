---
title: "AURA: Intent-Directed Probing for Implicit-Need Surfacing in Situated LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.05557"
tags: ["AURA", "隐式意图", "工具调用"]
---

# AURA: Intent-Directed Probing for Implicit-Need Surfacing in Situated LLM Agents

提出在感知与工具调用间插入IntentFrame推断隐式需求的AURA，100条查询基准上隐式需求覆盖率提升0.07，且事实查询探测次数减少82%。

[阅读原文](https://arxiv.org/abs/2606.05557)

## 内容

arXiv:2606.05557v2 Announce Type: replace
Abstract: A situated query like "where is Lin Wei?" often encodes more than its literal content: the user may also want to know whether Lin Wei is free, in a good mood, or worth interrupting now. Standard tool-use agents answer the literal question and stop. AURA inserts an inference step between scene perception and tool use that produces an IntentFrame: a structured estimate of the implicit need with a scalar gap score that controls per-query probe budget and tool selection. On a 100-query four-scene implicit-intent benchmark, AURA improves implicit-need coverage over ReAct-style probing (Delta = +0.07, p < 10^-6); three of four scenes are individually significant, the gain reproduces on a second backbone, and a prompt ablation attributes the lift to gap calibration rather than answer memorisation. A component ablation localises the gain further: the gap-derived budget ceiling alone outperforms the full architecture (p = 0.02), and bin-wise calibration analysis (r = -0.33) identifies the gap score as a probe trigger rather than a calibrated value estimator. On factual lookup the controller trades raw accuracy for 82% fewer probes and zero forbidden-tool violations on a privacy-sensitive slice; scope conditions are detailed in Limitations. Code, simulator, and benchmark are released at https://github.com/innovation64/AURA, with the implicit-intent benchmark also on the HuggingFace Hub (innovation64/aura-implicit-intent).
