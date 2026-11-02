---
title: "Does Reasoning Make Language Models Agree?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41691"
tags: ["推理模式", "模型一致性", "模型单一化"]
---

# Does Reasoning Make Language Models Agree?

在9个模型3类任务上区分推理作为干预与作为行为，发现提高推理投入会提升模型间一致性，而推理链更长样本预测更分歧。

[阅读原文](https://arxiv.org/abs/2610.41691)

## 内容

arXiv:2610.41691v1 Announce Type: cross
Abstract: Language models face two opposing concerns: monoculture, in which models err in correlated ways, and multiplicity, in which equally accurate models make conflicting decisions. The rise of reasoning models has complicated this debate: On the one hand, reasoning may increase model agreement if models anchor on the same salient features or follow similar reasoning paths. On the other hand, stochastic reasoning traces may introduce additional branch points leading to more diverse predictions. We resolve this tension by distinguishing reasoning as an intervention from reasoning as an observed behavior. We compare agreement under controlled changes in reasoning effort with agreement across observed reasoning lengths, measuring both against the agreement expected from model accuracy. Across nine models from two developers and three classification tasks, enabling reasoning increases agreement between models evaluated on the same individuals. Yet the individuals who elicit longer reasoning traces receive less consistent predictions across models. Both patterns persist after accounting for differences in accuracy. Asking models to reason more thus promotes agreement, while observing them reason longer signals disagreement.
