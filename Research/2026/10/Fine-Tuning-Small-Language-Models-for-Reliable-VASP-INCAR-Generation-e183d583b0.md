---
title: "Fine-Tuning Small Language Models for Reliable VASP INCAR Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.05387"
tags: ["INCAR-SLM", "Qwen3-4B", "VASP"]
---

# Fine-Tuning Small Language Models for Reliable VASP INCAR Generation

微调Qwen3-4B并加确定性后处理VASPGuard，INCAR Score超GPT-5.4达15.55分。

[阅读原文](https://arxiv.org/abs/2608.05387)

## 内容

arXiv:2608.05387v1 Announce Type: cross
Abstract: Language models can prepare VASP INCAR files from natural-language requests, but so far only large proprietary cloud models come close to handling the tightly coupled, physics-sensitive settings reliably, a dependence that fits poorly with local, high-throughput materials workflows where privacy, cost, and offline deployment matter. We show that a small language model (SLM) can close this gap. The SLM is fine-tuned on reference VASP calculations and paired with VASPGuard, a deterministic post-processor that checks syntax, workflow, and material-dependent constraints; we call the combined model INCAR-SLM. On INCARBench, a benchmark for VASP INCAR generation, INCAR-SLM built on Qwen3-4B outperforms every general-purpose LLM evaluated, exceeding GPT-5.4 by 15.55 points on the 100-point INCAR Score. Most of this gain comes from fine-tuning, with VASPGuard correcting the errors that remain. We further find that model size matters less than expected: once fine-tuning and post-processing are applied, performance saturates at a few billion parameters, and Qwen3-4B outperforms larger models in the same family.
