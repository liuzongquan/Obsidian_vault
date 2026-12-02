---
title: "Can the Confidence and Decisions of System 1 Models Be Trusted? An Explainability and Perturbation Audit of Jev-Style Decision Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12521"
tags: ["决策模型", "置信度审计", "KernelSHAP"]
---

# Can the Confidence and Decisions of System 1 Models Be Trusted? An Explainability and Perturbation Audit of Jev-Style Decision Models

审计7个单次前向输出概率分布的决策模型，发现运行时置信度只是概率的重标定，同成本下精度优于同骨干生成模型。

[阅读原文](https://arxiv.org/abs/2611.12521)

## 内容

arXiv:2611.12521v2 Announce Type: replace-cross
Abstract: Typed decision models are a new kind of language model that skips text generation altogether: given a structured input and a set of declared questions, they return a probability distribution over the allowed answers in a single forward pass. This output format makes them natural targets for perturbation-based explanation methods, but it also makes their numbers easy to over-trust. We audit seven open-weight decision models from three architecture families and compare them with generative baselines built on the same backbone and on a different one, across five benchmarks covering natural language inference, syntactic shortcuts, clinical triage, prompt-injection detection, and planted decision rules. On the interface side, we show that the confidence score returned by the runtime is a fixed rescaling of the top probability rather than an independent uncertainty estimate, that asking several questions in one request can silently change answers on some models, and that binary questions need explicitly stated boundaries to be well calibrated. Compared with querying their own backbone in a single pass, decision models are more accurate at equal cost, and unlike chain-of-thought reasoning they never run out of token budget, a failure that makes reasoning-based guardrails fail open on attacks. On the explanation side, computing KernelSHAP in log-odds space brings no consistent benefit on natural text, but it recovers redundant (OR) feature interactions more reliably when probabilities saturate, at the expense of conjunctive (AND) ones.
