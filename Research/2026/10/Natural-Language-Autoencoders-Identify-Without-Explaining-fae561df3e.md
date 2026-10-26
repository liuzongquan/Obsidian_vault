---
title: "Natural Language Autoencoders Identify Without Explaining"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32691"
tags: ["自然语言自编码器", "可解释性", "忠实性"]
---

# Natural Language Autoencoders Identify Without Explaining

指出自然语言自编码器的重建成功只证明信息充分性，不证明解释忠实性。

[阅读原文](https://arxiv.org/abs/2610.32691)

## 内容

arXiv:2610.32691v1 Announce Type: new
Abstract: Natural Language Autoencoders (NLAs) express a model's internal activations in the form of readable text. The verbalizer turns an activation into an English explanation; the reconstructor then converts that explanation back into an activation, and the explanation is considered successful if the round trip brings back the original activation. We claim that this criterion evaluates whether the information is sufficient and does not address descriptive faithfulness. A sentence can contain sufficient information to make it possible to identify an activation even if it wrongly explains what the activation does: in the case of reconstruction, the primary aim is to accurately identify the activations and not to describe them. This issue has the same structure as the chain-of-thought faithfulness problem, in which verbal output that has been trained to go with a process is taken as a report on that process, and it parallels the dissociation between an individual's introspective report and the actual governing process as documented in human psychology. Although proposed as interpretability tools for the purpose of alignment, NLAs reintroduce, through unverified explanations, the epistemic problem that they were intended to resolve.
