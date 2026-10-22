---
title: "LongZero: Enhancing Long-Context Reasoning in LLMs from Zero Data"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30132"
tags: ["LongZero", "零数据RL", "长上下文"]
---

# LongZero: Enhancing Long-Context Reasoning in LLMs from Zero Data

提出LongZero让LLM自生成多跳与多轮检索任务，在零外部数据下通过GRPO提升长上下文推理。

[阅读原文](https://arxiv.org/abs/2610.30132)

## 内容

arXiv:2610.30132v1 Announce Type: new
Abstract: Reinforcement learning (RL) is an effective way to strengthen the long-context reasoning of large language models (LLMs), but it needs training data that are long, diverse, challenging, and verifiable. Human annotation of such data is expensive, naturally occurring data are too scarce to sustain RL, and existing synthesis methods depend on external corpora or stronger teacher models, which become harder to obtain as the trained models get stronger. Recently, RL from zero data, in which a model learns from tasks it proposes itself, has achieved excellent performance, but existing methods target short-context tasks. Therefore, we propose $\textbf{LongZero}$, a method that lets an LLM improve its own long-context reasoning without any external data. Instead of writing questions and answers over existing documents, LongZero first has the model synthesize the question and answer with its supporting evidence in a compact structured form, and only then separately expands the evidence into a long multi-document context. LongZero combines these self-written multi-hop reasoning tasks with self-written multi-round retrieval tasks and trains the model with GRPO. We evaluate LongZero on two LLMs across five long-context reasoning benchmarks and compare it with RL on data synthesized from external corpora. Experimental results show that LongZero can generalize to real tasks, and outperforms both baselines, suggesting a viable and promising path to improving long-context reasoning of LLMs.
