---
title: "TypedBench: A Benchmark for Calibration, Framing Sensitivity, and Cost in System One Decision Models"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11392"
tags: ["TypedBench", "概率校准", "系统一决策"]
---

# TypedBench: A Benchmark for Calibration, Framing Sensitivity, and Cost in System One Decision Models

提出TypedBench评估类型化决策模型的校准、措辞敏感性与代价，发现宿主模型系统性欠自信。

[阅读原文](https://arxiv.org/abs/2610.11392)

## 内容

arXiv:2610.11392v1 Announce Type: new
Abstract: System One models output calibrated probabilities over typed answers such as categorical choices, ordinal levels, or binary outcomes, via a non-generative interface. Software can act on these probabilities through thresholds, cost-weighted choices, and escalation rules. Consequently, if these probabilities are miscalibrated or wording-sensitive, the software ma take unintended actions leaving human operators with no textual rationale to inspect. Current evaluations largely report accuracy and calibration on public classification datasets without a clear reference. We present TypedBench, a benchmark for typed decision models like Jev built from seven policy-labelled generators and nine evaluation suites. We report accuracy as median and range across paraphrases, and calibration error relative to the finite-sample noise floor of a matched, perfectly calibrated predictor. We assess probability quality through selective prediction, ordinal proper scoring rules, and realised cost under asymmetric cost matrices. We evaluate a hosted model, an open encoder, and a family of open decoders spanning 0.8B-9B parameters on identical items. The hosted model follows the stated policy but is wording-sensitive and systematically underconfident; under asymmetric costs, using its probabilities can be worse than taking its top answer. Decoders route exactly and are slow as options or questions are added. The decoder is least accurate on policy questions and degrades with more options. Overall, typed decision models must be evaluated jointly on policy adherence, wording robustness, probability quality, and induced decision outcomes.
