---
title: "How New Reasoning Strategies Emerge in RL Post-Training: A Controlled Study"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.07646"
tags: ["RL后训练", "GRPO", "推理策略涌现"]
---

# How New Reasoning Strategies Emerge in RL Post-Training: A Controlled Study

在可控重写语法环境中对照RL与拒绝微调，发现RL通过先强化原子归约再走向组块压缩形成新推理策略，并在Qwen3-4B布尔化简任务上复现。

[阅读原文](https://arxiv.org/abs/2607.07646)

## 内容

arXiv:2607.07646v3 Announce Type: replace
Abstract: Does reinforcement learning (RL) post-training with verifiable rewards build new reasoning procedures, or merely reweight behaviors already latent in the base model? We study this question in a fully observable rewrite-grammar environment where the pretraining distribution is known and every generated rewrite can be audited. A Transformer is pretrained on primitive symbol-rewrite chains and post-trained with only a binary final-answer reward. RL solves held-out problems that remain rarely solved by the pretrained model even under much larger sampling budgets, while rejection fine-tuning (RFT) improves early but plateaus. Trace analysis reveals a phased mechanism: RL first strengthens primitive reductions, then enters a chunking phase, composing them into valid compressed procedures---macro contractions that collapse sequential reductions and parallel contractions that combine independent ones---which are reused and consolidated into a stable repertoire. RL's advantage over RFT lies not in exploration volume but in selectivity: RFT produces many invalid shortcut-like rewrites, whereas RL concentrates exploration into valid reusable structure. Pretraining ablations show that strategy emergence depends on whether pretraining organizes primitive competence into reduction procedures that RL can later compress. The central result carries over to a pretrained LLM: on Boolean circuit simplification, GRPO makes valid compressed solutions accessible to Qwen3-4B at pass@16 that its starting policy rarely produces at pass@1024, and the learned macros transfer to new variable bindings and to a schema never required during training. The base model provides weak procedural ingredients; RL builds them into reliable higher-level strategies.
