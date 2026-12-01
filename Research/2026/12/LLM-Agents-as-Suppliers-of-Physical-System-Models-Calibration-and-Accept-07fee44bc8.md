---
title: "LLM Agents as Suppliers of Physical System Models: Calibration and Acceptance in Modelica"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.25019"
tags: ["Modelica", "LLM建模", "模型验收"]
---

# LLM Agents as Suppliers of Physical System Models: Calibration and Acceptance in Modelica

让LLM编码智能体依据交付说明构建Modelica模型，讨论行为之外的物理不变量等验收层与58次失败运行的成因。

[阅读原文](https://arxiv.org/abs/2610.25019)

## 内容

arXiv:2610.25019v2 Announce Type: replace-cross
Abstract: To procure a model of a device, a client hands a supplier a description, sometimes with recorded data or a target response, and accepts the model against this handover. We let LLM coding agents act as the supplier on handovers with data, building Modelica models from library components for four simulated systems and a real switching magnet, and ask what acceptance certifies. Several agents reach the noise floor, but a handover admits a set of models, because the description leaves parts of the structure open and the data narrow it only to the agreed accuracy. We therefore accept any member of this set instead of matching one reference, and add layers above behaviour, among them a physical invariant, which exposes an energy-creating model at the noise floor. Interpretability becomes a property of the delivered model: it can be tested on a variant, judged by an expert where no variant exists, and shaped by the handover. Among the 58 failed runs of the nine LLMs that reach the noise floor on the simulated systems, 39 are fits delivered above the acceptance threshold on their own fitting data, where the handover left open how close is close enough. In a follow-up on three cells with many such fits, stating a threshold makes the agents compare against it, and more deliveries pass. Some deliveries break the task's library rule without their reports flagging it, which only a reading of the file reveals.
