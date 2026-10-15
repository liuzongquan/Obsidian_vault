---
title: "Do Syntax Heads Influence Model Behavior?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19231"
tags: ["句法注意力头", "因果干预", "语言模型行为"]
---

# Do Syntax Heads Influence Model Behavior?

通过强制句法注意力头关注干扰名词等干预，检验其是否对模型句法预测有因果作用，结果仅在两项指标之一中显示出显著强于随机头的影响。

[阅读原文](https://arxiv.org/abs/2610.19231)

## 内容

arXiv:2610.19231v1 Announce Type: new
Abstract: Transformer language models develop attention heads that specialize in syntactic relations, for example, attending from verbs to their subjects. Do these heads play a causal role in the model's syntactic predictions? Evidence for such a role is mixed to negative: even when we force these heads to attend to a distractor noun other than the subject, the model's syntactic predictions are still more consistent with the subject than with the distractor. Interventions on specialized syntax heads had a significantly stronger effect on syntactic predictions than interventions on random heads, but only in one of the two measures we propose.
