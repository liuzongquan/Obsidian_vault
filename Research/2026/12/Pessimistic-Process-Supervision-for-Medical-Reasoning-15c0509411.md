---
title: "Pessimistic Process Supervision for Medical Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04036"
tags: ["过程奖励模型", "医疗推理", "错误溯源"]
---

# Pessimistic Process Supervision for Medical Reasoning

论文提出悲观式过程奖励模型，区分正确、错误与继承错误步骤并定位误差来源，从而提升医疗推理答案准确率。

[阅读原文](https://arxiv.org/abs/2612.04036)

## 内容

arXiv:2612.04036v1 Announce Type: new
Abstract: Early errors in medical reasoning may causally propagate to later reasoning steps and should therefore be detected and handled has soon as possible. We propose a pessimistic process reward model (PRM) that distinguishes correct, erroneous steps, and inherited errors, and predicts the source of each inherited error. By tracking these dependencies, the PRM can use later steps to locate earlier errors that were initially undetected and guide revision from their source. We show that revising from predicted error sources improves answer performance over strictly restarting from the first detected error. Our approach improves answer accuracy over binary PRM and naive pessimistic PRM by mimicking a smarter process supervision.
