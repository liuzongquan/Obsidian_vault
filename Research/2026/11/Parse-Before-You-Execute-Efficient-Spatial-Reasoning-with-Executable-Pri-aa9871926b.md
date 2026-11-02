---
title: "Parse Before You Execute: Efficient Spatial Reasoning with Executable Primitives"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41389"
tags: ["PEPS", "空间推理", "可执行原语"]
---

# Parse Before You Execute: Efficient Spatial Reasoning with Executable Primitives

提出先解析为可执行原语再执行的免训练智能体范式，用FESM模式约束查询承诺，提升空间推理准确率并减少调用轮次。

[阅读原文](https://arxiv.org/abs/2610.41389)

## 内容

arXiv:2610.41389v1 Announce Type: new
Abstract: Spatial reasoning in Vision-Language Models (VLMs) has increasingly benefited from tool-integrated pipelines that ground computation in explicit geometry. However, existing systems often compile queries into relatively open-ended artifacts, such as code, task constraints, tool plans, or gathered evidence, leaving what must be resolved before execution under-specified. This can lead to unnecessary tool acquisition and iterative refinement, while still producing plausible reasoning traces from incomplete spatial commitments. We identify this failure mode as under-committed query compilation. To address it, we propose PEPS, a training-free agentic paradigm Parsing Executable Primitives for Spatial reasoning under a typed FESM schema over Frame, Entity, State, and Metric. PEPS follows a parse-before-execute principle: the Parser commits each query to a compact set of executable requirements; the Executor selectively grounds the required primitives through fixed geometric APIs and deterministic computation; and the Verifier checks execution sufficiency, enabling early termination or targeted repair. Extensive experiments across challenging spatial reasoning benchmarks show that PEPS consistently improves reasoning accuracy while substantially reducing refinement rounds, API cost, and end-to-end latency over strong tool-integrated baselines. These results demonstrate that explicit requirement commitment can make tool-integrated spatial reasoning not only more reliable, but also more execution-efficient.
