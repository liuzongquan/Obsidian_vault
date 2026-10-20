---
title: "Defense via Consensus: Mitigating Subliminal Learning through Multi-Teacher Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.23394"
tags: ["MSCD", "多教师蒸馏", "后门防御"]
---

# Defense via Consensus: Mitigating Subliminal Learning through Multi-Teacher Distillation

提出多源共识蒸馏MSCD，利用多数据集微调模型的一致性生成替代回答，抑制投毒与潜意识学习引入的不良行为。

[阅读原文](https://arxiv.org/abs/2607.23394)

## 内容

arXiv:2607.23394v2 Announce Type: replace
Abstract: Fine-tuning can introduce unwanted behaviors through deliberate poisoning or unexpected generalization from seemingly benign data. Because these effects may be difficult to anticipate or detect, we seek robustness in the fine-tuning process itself. Our premise is that datasets independently collected for the same task would share the intended capability while differing in their unwanted effects. This creates an opportunity to learn from agreement across sources while reducing dependence on any individual source. We introduce Multi-Source Consensus Distillation (MSCD): we fine-tune one model on each dataset, use agreement among these models to generate replacement training responses, and train a fresh student on the resulting data. We develop minimum and base-relative rules for combining the models' predictions, with extensions that accommodate useful behaviors learned by only some models or expressed in different words. Experiments on controlled poisoning, subliminal learning, and emergent misalignment show suppression of unwanted behavior while retaining shared benefits. In a practical language-understanding task, MSCD retains intent-classification capability while reducing unsafe medical advice introduced during fine-tuning. Comparing distilled students with direct consensus decoding shows that distillation closely preserves the measured desirable and undesirable behavior rates while replacing multiple model evaluations per generated token with a single student evaluation.
