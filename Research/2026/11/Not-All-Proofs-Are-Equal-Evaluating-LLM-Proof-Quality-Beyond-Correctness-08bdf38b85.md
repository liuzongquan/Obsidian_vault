---
title: "Not All Proofs Are Equal: Evaluating LLM Proof Quality Beyond Correctness"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.10379"
tags: ["ProofRank", "证明质量", "数学推理"]
---

# Not All Proofs Are Equal: Evaluating LLM Proof Quality Beyond Correctness

提出超越正确性的证明质量基准ProofRank，从简洁性、计算量、多样性等维度评测。

[阅读原文](https://arxiv.org/abs/2605.10379)

## 内容

arXiv:2605.10379v3 Announce Type: replace
Abstract: Large language models (LLMs) have become capable mathematical problem-solvers, often producing correct proofs for challenging problems. However, correctness alone is not sufficient: mathematical proofs should also be clear, insightful, contain transferable knowledge, and be generally useful to the reader. While proof quality is subjective and depends on the reader and context, many of its components can be made concrete. In this work, we identify such components and introduce ProofRank, a benchmark curated from challenging competitions that measures several scalable proxies of proof quality: (i) conciseness - quantifying whether proofs avoid unnecessary steps; (ii) computational ease - the extent to which a proof relies on tedious calculations; (iii) cognitive simplicity - how accessible the used proof techniques are; (iv) diversity - how varied a model's proofs for a single problem are; and (v) adaptivity - how well a model can follow a specified technique. We find proof quality varies substantially across models along dimensions that correctness largely fails to capture. Every proof-level proxy can be steered through prompting, but often at a moderate correctness cost. ProofRank thus captures important aspects of mathematical proofs beyond correctness, and indicates the need for models that produce proofs which are not only correct but also valuable.
