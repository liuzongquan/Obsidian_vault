---
title: "Compiling Autoregressive LLM Control into Policy-Exact Parallel Inference for Hierarchical RAG"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30664"
tags: ["层次RAG", "并行推理", "控制编译"]
---

# Compiling Autoregressive LLM Control into Policy-Exact Parallel Inference for Hierarchical RAG

把LLM在文档树上的控制动作编译为一次预填充加树因果探针的并行推理，控制延迟较串行解码降低35-47%。

[阅读原文](https://arxiv.org/abs/2610.30664)

## 内容

arXiv:2610.30664v1 Announce Type: new
Abstract: Large language models increasingly act as controllers in structured decision pipelines, yet their decisions are still executed by autoregressive text decoding. Hierarchical RAG is one such setting: at each frontier of a document tree, an LLM commits to $b$ of $k$ sections under an input-dependent action grammar, executed as either failure-prone free-form JSON or reliable but strictly serial grammar-constrained generation. We show that this serialization is unnecessary for bounded-horizon control: the reachable future forms a shallow action-prefix tree, which we compile --- one root prefill plus one tree-causal probe evaluate every prefix-conditioned action distribution with serial decoding's tokens, positions, and causal ancestry. A prefix-state lemma makes compiled control policy-exact in exact arithmetic: the same policy with a two-forward critical path and zero output tokens. One further probe pass certifies the exact order-marginalized MAP set. Across four document-disjoint splits and two scales on the primary MetaX device, compiled control matches the serial policy on $84$--$89\%$ of questions --- every instrumented divergence a floating-point near-tie --- and cuts control latency by $35$--$47\%$ versus token-wise serial decoding and $6$--$7\%$ versus an idealized chunked engine; an H800 repetition preserves the ordering.
