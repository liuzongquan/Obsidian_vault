---
title: "Judges Follow the Reference: The Derivation Gap in Verifying Tool-Call Arguments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18497"
tags: ["工具调用", "裁判模型", "DeRef"]
---

# Judges Follow the Reference: The Derivation Gap in Verifying Tool-Call Arguments

发现工具调用裁判在输入缺少参考值时更易拒收正确参数（推导鸿沟），提出DeRef为其生成参考，受控测试AUROC升至98.40-99.59。

[阅读原文](https://arxiv.org/abs/2610.18497)

## 内容

arXiv:2610.18497v1 Announce Type: new
Abstract: Tool-call judges evaluate argument values proposed by LLM agents. We find that they accept a correct value less often when their input holds no reference for it, that is, no text that says what the value should be. This happens when the value is a default value from the function schema that the user did not mention, when it has to be inferred, or when the text it comes from was cut from the judge input. We call this drop in acceptance the derivation gap. It appears across all seven judges we evaluate, including System One models CLM and Jev. The gap is not only a truncation artifact: correct default values have the largest gap on a benchmark with no truncation. A controlled source-relocation test shows that judges follow the reference in their input: they favor a visible incorrect value over a correct value whose source is hidden. We introduce DeRef (Derived Reference): a separate model reads the full history without seeing the candidate and writes a reference for the judge. Across three benchmarks, DeRef improves overall argument AUROC for all judges tested. On the controlled test, it raises AUROC from chance or below to between 98.40 and 99.59.
