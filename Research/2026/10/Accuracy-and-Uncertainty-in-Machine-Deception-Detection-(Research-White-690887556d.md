---
title: "Accuracy and Uncertainty in Machine Deception Detection (Research White Paper)"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15314"
tags: ["欺骗检测", "不确定性", "Liars' Bench"]
---

# Accuracy and Uncertainty in Machine Deception Detection (Research White Paper)

提出Machine Deception Detector，读取LLM所有层并校准阈值，用集成估计欺骗分数不确定性，测试Liars' Bench。

[阅读原文](https://arxiv.org/abs/2610.15314)

## 内容

arXiv:2610.15314v1 Announce Type: cross
Abstract: A deception detector is only as useful as the trust its alarms deserve. Like a polygraph, detectors that read a language model's internal activations can catch deceptive responses that look honest. Yet current detectors depend on which layers they read, weaken on broader tests, and do not state how certain their alarms are. This white paper proposes the Machine Deception Detector, which targets both detection accuracy and the uncertainty of detector scores. The detector reads every layer of the language model, learns which tokens carry evidence of deception using only response labels, and calibrates its alarm threshold so that its false--positive rate stays below a prescribed level. An ensemble of such detectors measures the uncertainty of each score and raises an alarm only when its members agree, with a confidence level that sets how certain each alarm must be. The proposed evaluation trains on instructed honest and deceptive statements, tests on five unseen deceptive tasks of Liars' Bench read by six Qwen3 models from 0.6B to 32B parameters, and is designed to also show which layers carry the deception feature and how this changes with model size.
