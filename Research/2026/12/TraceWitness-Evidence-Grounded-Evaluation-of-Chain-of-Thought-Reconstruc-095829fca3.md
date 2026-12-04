---
title: "TraceWitness: Evidence-Grounded Evaluation of Chain-of-Thought Reconstructions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05074"
tags: ["TraceWitness", "思维链重建", "执行保真"]
---

# TraceWitness: Evidence-Grounded Evaluation of Chain-of-Thought Reconstructions

TraceWitness按执行证据评测CoT重建，Web-Bench上语义相似度71.75但仅复原16.21%标注步骤。

[阅读原文](https://arxiv.org/abs/2612.05074)

## 内容

arXiv:2612.05074v1 Announce Type: new
Abstract: Chain-of-thought (CoT) reconstructions can offer plausible reasoning while misrepresenting what a tool-using agent did or knew before acting in a specific run. Across non-agentic question answering tasks without external tools, CoT construction methods yield relatively close scores, but shifting to multi-turn tool-using agent tasks widens performance gaps sharply and exposes discrepancies between overall semantic resemblance and execution fidelity. We introduce TraceWitness, a benchmark and evaluation framework that assesses each reconstruction against a designated execution. When native CoT is available, the native-reference track measures recovery of annotated reasoning steps; when unavailable, the observable track tests whether the reconstruction explains logged decisions using evidence available before each action. Both tracks evaluate tool-fact coverage, tool-evidence precision, and critical errors, supported by a deterministic verifier that checks verbatim quotations, event references, and event order. Across seven methods evaluated on multiple benchmarks, six produced scorable reconstructions while one could not be reproduced on current models due to time sensitive applicability. On Web-Bench, Trace Inversion reaches 71.75/100 in semantic similarity to native CoT yet recovers only 16.21% of annotated steps on average, showing why execution grounded evaluation is needed to assess reconstruction methods and their data quality. We release the TraceWitness dataset on Hugging Face (Wang et al., 2026b). TraceWitness evaluator is available at https://github.com/C1ove-ai/tracewitness-evaluator.
