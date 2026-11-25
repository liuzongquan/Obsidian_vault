---
title: "Parse Before You Execute: Efficient Tool-Integrated Spatial Reasoning Agents with Executable Primitives"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41389"
tags: ["PEPS", "空间推理Agent", "可执行原语"]
---

# Parse Before You Execute: Efficient Tool-Integrated Spatial Reasoning Agents with Executable Primitives

提出免训练Agent框架PEPS，先按FESM模式提交可执行原语再执行校验，提升精度并降低延迟与API成本。

[阅读原文](https://arxiv.org/abs/2610.41389)

## 内容

arXiv:2610.41389v2 Announce Type: replace
Abstract: Spatial reasoning in Vision-Language Models (VLMs) has increasingly benefited from tool-integrated pipelines that ground computation in explicit geometry. However, existing systems often compile queries into relatively open-ended artifacts, such as code, task constraints, tool plans, or gathered evidence, leaving what must be resolved before execution under-specified. This can lead to unnecessary tool acquisition and iterative refinement, while still producing plausible reasoning traces from incomplete spatial commitments. We identify this failure mode as under-committed query compilation. To address it, we propose PEPS, a training-free agent Parsing Executable Primitives for Spatial reasoning under a typed FESM schema over Frame, Entity, State, and Metric. PEPS follows a parse-before-execute principle: the Parser commits each query to a compact set of executable requirements; the Executor selectively grounds the required primitives through fixed geometric APIs and deterministic computation; and the Verifier checks whether these requirements are fulfilled, enabling early termination or targeted repair. Experiments on three spatial reasoning benchmarks and four VLM backbones show that PEPS improves reasoning accuracy while substantially reducing refinement rounds, API cost, and end-to-end latency over strong tool-integrated baselines. These results demonstrate that knowing what a query requires before execution makes tool-integrated spatial reasoning not only more reliable, but also more efficient.
