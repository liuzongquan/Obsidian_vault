---
title: "LUCA: A Synthetic World for Experimental Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03100"
tags: ["LUCA", "实验推理", "合成环境"]
---

# LUCA: A Synthetic World for Experimental Reasoning

提出评估实验推理过程的合成世界LUCA；作者注明当前版本实验结果受实现问题影响。

[阅读原文](https://arxiv.org/abs/2611.03100)

## 内容

arXiv:2611.03100v3 Announce Type: replace
Abstract: [Note, November 2026: the experimental results in this version are affected by implementation issues in the simulation environment and should not be relied upon pending correction. See the author note on page 1.]
An experimental agent can succeed for the wrong reasons. Evaluations, however, often focus on the outcome, not the experiments, evidence, and inferences that produced it. We introduce LUCA, a configurable synthetic world for evaluating this process under fully known ground truth. Agents learn unknown regulatory systems through budgeted experimentation, then predict unseen interventions, diagnose hidden faults, and attempt rescues. This setup allows us to evaluate experiment selection, prediction, diagnosis, and intervention separately.
Across seven frontier LLMs and three baselines, these capabilities dissociate sharply. Agents frequently rescue malfunctioning systems while diagnosing the wrong fault; diagnosis varies 7x across models while prediction varies only 1.4x. Models also adopt surprisingly different experimental strategies, and greater exploration does not reliably yield better performance. In one failure mode, agents often perform the experiment needed to distinguish competing causes, but still fail to use the resulting evidence. LUCA turns these hidden failures into measurable behaviours, providing a controlled environment to study where experimental agents succeed and fail. Code: https://github.com/RelationRx/luca.
