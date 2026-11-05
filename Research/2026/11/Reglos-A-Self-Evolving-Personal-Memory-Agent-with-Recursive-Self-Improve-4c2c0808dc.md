---
title: "Reglos: A Self-Evolving Personal Memory Agent with Recursive Self-Improvement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06049"
tags: ["Reglos", "个人记忆智能体", "自我进化"]
---

# Reglos: A Self-Evolving Personal Memory Agent with Recursive Self-Improvement

论文提出免训练个人记忆智能体Reglos，在PersonaMem-v2与LongMemEval-S上超越Mem0等方法。

[阅读原文](https://arxiv.org/abs/2611.06049)

## 内容

arXiv:2611.06049v1 Announce Type: new
Abstract: Personal agents draw on past conversations to tailor their responses to each user. Their memory systems store and update what each user says, and coding agents now also rewrite the harness that turns this memory into the model's context. Such patches risk overfitting, because one tested only on the failures it targets can fix those cases and help nowhere else. We present Reglos, a training-free personal memory agent that tests whether harness changes help beyond the failures they were written to fix. Its self-evolving memory adds to each user's append-only record with every conversation, as new preferences supersede old ones and facts can be forgotten. Its harness improves through recursive self-improvement, in which a coding agent proposes patches from failure traces and a critic from a second model family screens each one for benchmark gaming. After the harness is frozen, a fixed evaluator decides which further patches to accept. With the same backbone behind every system, Reglos outperforms state-of-the-art memory systems such as Mem0, MemOS and EverOS, reaching 61.3% and 84.0% on PersonaMem-v2 and LongMemEval-S with Qwen3.8-27B, and 57.5% and 87.2% with GPT-5.6 Luna.
