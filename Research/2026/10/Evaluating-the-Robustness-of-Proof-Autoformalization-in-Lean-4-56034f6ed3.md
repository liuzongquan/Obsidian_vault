---
title: "Evaluating the Robustness of Proof Autoformalization in Lean 4"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.14867"
tags: ["Lean 4", "自动形式化", "鲁棒性"]
---

# Evaluating the Robustness of Proof Autoformalization in Lean 4

首次研究Lean 4证明自动形式化的鲁棒性，构建全局改写与局部改动扰动基准并评测七个模型。

[阅读原文](https://arxiv.org/abs/2606.14867)

## 内容

arXiv:2606.14867v2 Announce Type: replace-cross
Abstract: Proof autoformalization aims to translate a mathematical informal proof in natural language into a formal proof in a formal language such as Lean 4. Existing LLM-based models for proof autoformalization are typically evaluated only on well-formed informal proofs from curated datasets. We argue that a robust proof autoformalizer must remain faithful even for informal proofs that diverge from these idealized ones, and we present the first study on the robustness of proof autoformalization models. We formulate two categories of perturbations: a global perturbation paraphrases the informal theorem-proof pair in a different style, under which the formalization should remain consistent; a local perturbation alters a value, symbol, or proof step, possibly in a counterfactual way, and a robust formalization should faithfully reflect the perturbation rather than reverting to the original or inferring a different one on its own. We build a benchmark with both perturbations on miniF2F and MATH-500, and automatically measure how stable a proof autoformalization's correctness is under global perturbations and how faithfully its output reflects local perturbations. We evaluate seven recent models: their correctness varies under global perturbations, and they mostly fail to remain faithful under local perturbations.
