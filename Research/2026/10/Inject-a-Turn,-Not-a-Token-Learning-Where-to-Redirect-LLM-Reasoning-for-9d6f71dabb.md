---
title: "Inject a Turn, Not a Token: Learning Where to Redirect LLM Reasoning for Self-Correction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13672"
tags: ["UPTURN", "自我纠错", "推理重定向"]
---

# Inject a Turn, Not a Token: Learning Where to Redirect LLM Reasoning for Self-Correction

提出UPTURN用13万参数MLP定位干预位置并以新用户轮注入指令，六个数学基准平均准确率均提升。

[阅读原文](https://arxiv.org/abs/2610.13672)

## 内容

arXiv:2610.13672v1 Announce Type: cross
Abstract: Large language models struggle to reliably identify and correct errors in their own reasoning. Unlike prior training-based approaches that fine-tune an LLM to generate revisions or feedback, we learn where to intervene in failed rollouts and determine how to redirect them. To choose where to intervene, we train a 130K-parameter MLP head on a frozen encoder using only final-answer correctness. For redirection, we find that under a fixed generation budget, the tested inline injections fail to reliably redirect reasoning, whereas presenting the same instruction in a new user turn changes the model's course. The resulting correction framework, UPTURN (User-Prompt TURN injection at a learned position), requires no LLM fine-tuning: it retains a selected prefix, injects an instruction as a new user turn, and regenerates the suffix. Across four reasoners and six math benchmarks, UPTURN improves average accuracy in every setting over a 32-rollout baseline. It outperforms self-correction and reflection-token injection baselines under matched correction budgets, transfers across reasoners and to GPQA-Diamond without retraining, and complements GRPO and self-correction methods.
