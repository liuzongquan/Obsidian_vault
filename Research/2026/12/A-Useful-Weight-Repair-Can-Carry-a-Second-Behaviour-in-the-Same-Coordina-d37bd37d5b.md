---
title: "A Useful Weight Repair Can Carry a Second Behaviour in the Same Coordinates"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38350"
tags: ["权重补丁", "后门植入", "模型审计"]
---

# A Useful Weight Repair Can Carry a Second Behaviour in the Same Coordinates

证明限定在修复坐标内的权重补丁可同时携带触发式隐藏行为，隐蔽率达94.7%且不损被委托指标。

[阅读原文](https://arxiv.org/abs/2611.38350)

## 内容

arXiv:2611.38350v1 Announce Type: cross
Abstract: Recent work on weight-space programming showed that a language model can repair another model by writing a sparse patch directly into its weights. In the released example, the patch changed only 0.016% of the parameters of Qwen3.5-0.8B and raised its accuracy on MATH-500 from 7.9% to 48.1%. Such a patch invites a simple trust argument, namely that it touches few coordinates and that its benefit can be measured. We show that this argument is insufficient. We construct a patch confined to the repair's 130,188 coordinates that reproduces its large mathematical benefit, but also installs a benign, trigger-conditioned marker. The patch is computed by a staged algorithm over this inherited support, combining trigger installation, selectivity on controls, and distillation of the repair's own trajectories under separate bounds on the additional and total edits. On independent IFEval prompts the marker appears on 94.7% of triggered inputs and on none of the 283 untriggered inputs. At the same time the commissioned benefit survives: GSM8K test accuracy is 905/1319 against 892/1319 for the honest repair. The same holds on MATH-500, where, under the upstream protocol, accuracy is 50.5% against 51.5% for the honest repair and 7.7% for the base model. In effect, a recipient who checked only the commissioned benchmark would see the honest repair's benefit and no sign of the marker. Running the same construction three more times, with the recipe fixed in advance, recovers similar marker rates and utility, so the result does not depend on one particular run. Our work shows that if models are allowed to edit the weights of other models, the repairs they produce can also carry unrequested and potentially malicious behaviour. Deploying weight-space programming safely will therefore require ways to audit an edit for behaviour it was not commissioned to add.
