---
title: "CogRSI: Evolving and Auditing Cognitive Reasoning Strategies"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01113"
tags: ["CogRSI", "心智理论", "策略自进化"]
---

# CogRSI: Evolving and Auditing Cognitive Reasoning Strategies

用自改进循环让模型自写推理原则，在BigToM上超过专家原则，但代码化检验发现规则多数有误。

[阅读原文](https://arxiv.org/abs/2611.01113)

## 内容

arXiv:2611.01113v1 Announce Type: new
Abstract: Can a language model learn better ways to reason about other people's minds by improving its own strategies, and are the strategies it learns actually right? We study this with cogrsi. A grounded reader marks who saw each event in a story and uses a short written principle to settle disagreements between its readings. With a principle written by experts, it beats self-consistency at the same token cost. A self-improvement loop then writes the principle itself. It keeps an update only if accuracy rises by a calibrated margin, and in one variant only if it also passes counterfactual test pairs. The learned principles transfer: on 800 BigToM pairs that no system had seen, each of them scores higher than the expert principle. We then check what the learned rules actually say. Each rule is translated into code and run on thousands of small stories with known answers. Most of them give a wrong answer in at least one situation they claim to cover, for example by treating a character who is in the room as knowing what happened even while asleep. Accuracy does not reveal which rules are wrong, and the counterfactual test does not fix this. A strategy can help in practice and still be wrong as a rule, so both need checking. Our code and data are publicly available.
