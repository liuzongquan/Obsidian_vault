---
title: "Reading Fine-Tuning Diffs Through Lenses: Model Diffing for Backdoor Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34758"
tags: ["模型差分", "后门检测", "J++透镜"]
---

# Reading Fine-Tuning Diffs Through Lenses: Model Diffing for Backdoor Detection

论文提出统一token读数评分，比较权重/激活/输出模型差分，ΔW J++在12个设置中11个将后门词排进前十。

[阅读原文](https://arxiv.org/abs/2611.34758)

## 内容

arXiv:2611.34758v1 Announce Type: cross
Abstract: We introduce a common scoring system based on token readouts to evaluate weight, activation and output-based model diffing methods for backdoor detection in fine-tuning processes. We also improve existing weight and activation based methods by incorporating the $J$-lens and its refinement, the $J{+}{+}$-lens. We test our setup in experiments where we compare a backdoored model with the base model from which it was fine-tuned. Our results show that incorporating the $J{+}{+}$-lens improves the weight-based method in all our settings, while the $J$-lens improves its ranks within single layers. The strongest single method is $\Delta W J{+}{+}$, the weight difference decoded through the $J{+}{+}$-lens of the base model, which ranks a token naming the backdoor among its first ten tokens in 11 of our 12 settings. Moreover, we show that output and activation based methods such as ADL and Diff Mining can easily break if the backdoored model is penalised during fine-tuning for giving the backdoor's words probability on clean inputs, whereas the weight-based methods are not affected. Conversely, permuting the hidden units or training only the layers that read the residual stream hides the backdoor from the weight-based methods but not from ADL and Diff Mining. No single method resists both attacks.
