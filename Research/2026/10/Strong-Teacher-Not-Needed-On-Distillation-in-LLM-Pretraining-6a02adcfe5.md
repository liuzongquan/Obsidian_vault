---
title: "Strong Teacher Not Needed? On Distillation in LLM Pretraining"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.23857"
tags: ["知识蒸馏", "预训练", "弱教师"]
---

# Strong Teacher Not Needed? On Distillation in LLM Pretraining

研究LLM预训练蒸馏，发现混合损失下弱教师也能提升大学生，更强教师收益可能饱和。

[阅读原文](https://arxiv.org/abs/2605.23857)

## 内容

arXiv:2605.23857v2 Announce Type: replace-cross
Abstract: Knowledge distillation generally assumes a strong-to-weak relationship where stronger teachers yield better students. In this work, we examine this assumption about distillation in large language model pretraining. By varying architecture sizes and training token budgets, we create strong-to-weak, same-level, and weak-to-strong teacher-student relationships, and study distillation's effectiveness under each. We find that the teacher need not be strong: with proper mixing of the language modeling and knowledge distillation losses, even small and undertrained teachers improve larger students. At the same time, a stronger teacher is not always better: pushing the teacher further, through more parameters or more training tokens, can saturate or even reverse the distillation gains. We further observe that distillation improves generalization (out-of-distribution and downstream performance) more readily than in-domain fitting. Together, these results challenge the common belief that distillation pretraining always requires a strong teacher.
