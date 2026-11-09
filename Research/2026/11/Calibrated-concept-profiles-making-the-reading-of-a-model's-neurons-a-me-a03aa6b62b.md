---
title: "Calibrated concept profiles: making the reading of a model's neurons a measurement"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09196"
tags: ["概念剖面", "神经元读取", "OpenCoder"]
---

# Calibrated concept profiles: making the reading of a model's neurons a measurement

提出校准概念剖面，将神经元直接读取变为带噪声单位的测量，并在OpenCoder-1.5B两万亿token训练中追踪。

[阅读原文](https://arxiv.org/abs/2611.09196)

## 内容

arXiv:2611.09196v1 Announce Type: new
Abstract: Interpretability has largely moved from reading a model's neurons directly to reading a second model trained on the first: a probe, a sparse autoencoder, a crosscoder. The move answered real faults -- mixed meanings, thresholds without a unit, readings that did not transfer from one study to the next -- but gave up what a direct reading alone provides: nothing trained in between, the neurons themselves named, and a reading that can be repeated and compared. Here the direct reading is made a measurement.
A neuron's activation varies with the prompt, so its reading is a distribution over a population of stimuli. We declare that population: every factor around a target construct is drawn at its rate in a reference corpus and logged.
From the declared distribution we generate a battery of prompts, and draw it twice. From the battery we compute the calibrated concept profile, one number per neuron, stated in units of the neuron's own spread on ordinary input; the two draws give every number a noise unit. Before the profile is read, a fixed set of checks licenses the battery on the model, and the smallest change the profile can resolve across training checkpoints is measured.
Realised for Python on OpenCoder-1.5B and followed across checkpoints spanning two trillion training tokens, the profile gives what the alternatives do not report: a unit on every number, a chance level for every comparison, and which neurons carry a construct at every checkpoint.
The battery, the code and the data behind every result are released.
