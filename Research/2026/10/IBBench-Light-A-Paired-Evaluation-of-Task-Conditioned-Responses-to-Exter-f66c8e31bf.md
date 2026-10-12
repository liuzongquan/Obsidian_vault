---
title: "IBBench-Light: A Paired Evaluation of Task-Conditioned Responses to External Directives"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.13725"
tags: ["IBBench", "配对评测", "指令遵循"]
---

# IBBench-Light: A Paired Evaluation of Task-Conditioned Responses to External Directives

提出IBBench-Light配对评测，检验量化指令模型对外部记录执行与处理两类指令的联合成功率。

[阅读原文](https://arxiv.org/abs/2609.13725)

## 内容

arXiv:2609.13725v3 Announce Type: replace
Abstract: An external record may contain a procedure to apply or text to read, depending on the user's request. IBBench-Light tests both uses against the same record. Twelve semantic bases yield 144 matched pairs per model; four quantized instruction models produced 1,152 archived greedy responses. Paired exact-contract accuracy (PECA) requires both members to satisfy their output contracts. Qwen succeeds on 132 execute and 109 process prompts, but only 97 complete pairs, showing what marginal averages omit. We audit literal-target exposure and case normalization, then add 1,722 logged CPU generations to test directive-absent controls, twelve additional semantic bases, within-base wording changes, and generation stopping. In the pinned Phi rerun, changing the end-of-sequence (EOS) set changes exact paired success from 0/144 to 62/144. A bounded IHEval comparison uses the same SmolLM2 checkpoint and output budget while preserving its published instruction roles and scorer. The benchmark measures conditional task and output-contract success. Its task margins and paired count need to be read together with the stopping policy.
