---
title: "perturber: A Stateless Service for Semantics-Preserving Text Perturbations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12667"
tags: ["perturber", "文本扰动", "语义保持"]
---

# perturber: A Stateless Service for Semantics-Preserving Text Perturbations

发布perturber无状态服务与Python库，每次调用施加一个语义保持扰动，含68种扰动和11个家族。

[阅读原文](https://arxiv.org/abs/2610.12667)

## 内容

arXiv:2610.12667v1 Announce Type: new
Abstract: Large language model (LLM) evaluations on clean benchmarks overstate model robustness: real inputs arrive perturbed, and these meaning-preserving variants routinely move model answers. Studying this systematically requires applying perturbations one at a time, reproducibly, and identically wherever they run, yet existing tools couple them to a benchmarking stack rather than packaging them as a reusable transform layer. We present perturber, a stateless service and Python library that applies exactly one semantics-preserving perturbation per call, drawn from a first-party catalog of 68 perturbations across 11 families. It turns on a single primitive, with composition left to the caller chaining calls, so the service and the library produce identical output by construction. We evaluate the tool itself, its correctness, reproducibility, and cost, rather than any model's robustness, measuring meaning-preservation per perturbation rather than assuming it. The demonstration adds a live playground, an introspectable catalog for benchmark selection, and a one-command reproducible evaluation.
