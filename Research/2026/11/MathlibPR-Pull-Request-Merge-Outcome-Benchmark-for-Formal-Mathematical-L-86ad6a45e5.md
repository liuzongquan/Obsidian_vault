---
title: "MathlibPR: Pull Request Merge-Outcome Benchmark for Formal Mathematical Libraries"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.07147"
tags: ["MathlibPR", "Lean", "代码评审基准"]
---

# MathlibPR: Pull Request Merge-Outcome Benchmark for Formal Mathematical Libraries

基于真实Mathlib4 PR历史构建合并结果预测基准，发现LLM与Agent难以区分可合并与仅构建通过的PR。

[阅读原文](https://arxiv.org/abs/2605.07147)

## 内容

arXiv:2605.07147v3 Announce Type: replace-cross
Abstract: The ecosystem of Lean and Mathlib has become the de facto standard for large language model (LLM) assisted formal reasoning with remarkable successes in recent years. Those successes, however, only consume Mathlib as an essential dependency but do not directly contribute to it. In the meantime, the growth of Mathlib has recently been bottlenecked by the review process, which requires human reviewers to judge whether proposed pull requests (PRs) follow the Mathlib's conventions and are worth integrating as part of a shared mathematical infrastructure. This leads to our central question: can LLMs help review Mathlib PRs? To this end, we introduce MathlibPR, a benchmark built from real Mathlib4 PR histories. We further propose a staged evaluation protocol and use it to evaluate both LLM models (e.g., DeepSeek, Qwen, Goedel, and Kimina) and LLM agents (e.g., Codex and Claude Code). Surprisingly, both LLM models and LLM agents struggle to distinguish merge-ready PRs from build-passing PRs that were revised or never merged. By turning Mathlib PR histories into a supervised signal, MathlibPR provides a step toward reviewer assistants and reward models that could help evaluate PRs and steer LLMs toward producing merge-ready Mathlib contributions.
