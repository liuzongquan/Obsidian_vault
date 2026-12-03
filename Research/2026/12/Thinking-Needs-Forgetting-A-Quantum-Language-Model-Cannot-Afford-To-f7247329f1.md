---
title: "Thinking Needs Forgetting: A Quantum Language Model Cannot Afford To"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03170"
tags: ["量子语言模型", "Wigner's friend", "退相干"]
---

# Thinking Needs Forgetting: A Quantum Language Model Cannot Afford To

以Qwen模型构造可逆量子推理实现，量化恢复干涉所需的量子比特退相干时间。

[阅读原文](https://arxiv.org/abs/2612.03170)

## 内容

arXiv:2612.03170v1 Announce Type: cross
Abstract: Everett's many-worlds interpretation describes observers with definite measurement records within a globally coherent quantum state. Wigner's friend asks what it would take for an outside observer to reveal interference between such branches. We make the question concrete by taking the friend to be a language model, which reasons about her measurement, and by representing her inference as a reversible quantum computation. For the 7- and 27-billion-parameter Qwen models, the implementations we study leave different records on trillions of auxiliary qubits in the two outcome branches. Recovering interference requires coherent control of these qubits. If each unprotected qubit relaxes independently, the interference visibility falls exponentially with the number of qubits whose records differ. Holding the 27B model's record unchanged for one hour while keeping 90% of the ideal visibility would require a qubit relaxation time of about 26 billion years, about twice the age of the Universe. Such a language model is an example of an agent that reasons about its measurement and meets a collapse-like measurement event in a coherent world, and the counts make that event quantitative, setting how fast the recoverable interference decays and how long the records must be held coherent.
