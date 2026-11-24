---
title: "Choose What Returns: Object-Aware KV Memory for Selective Recall in Interactive Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28137"
tags: ["对象感知KV", "交互视频生成", "选择性召回"]
---

# Choose What Returns: Object-Aware KV Memory for Selective Recall in Interactive Video Generation

提出对象感知KV记忆框架，让交互式长视频生成能按需召回人物与场景的过往外观。

[阅读原文](https://arxiv.org/abs/2611.28137)

## 内容

arXiv:2611.28137v1 Announce Type: cross
Abstract: Interactive long-video generation lets users build a story through successive prompts and reuse earlier characters and settings under new instructions. Existing memory methods retain past content, yet they often fail at precise selective recall, returning the wrong appearance of a person, mixing different people, or keeping an unrequested background. Based on our analysis of memory form and retrieval, we introduce an object-aware key--value (KV) memory framework for a frozen autoregressive diffusion generator. It keeps the original KV of tracked object regions, selects background KV outside them by attention-scores, and links each memory with a readable record of its source scene and observed appearance. An LLM selects the requested records, and a memory integrator supplies their KV for generation under the current prompt. We also introduce a six-scene evaluation that tests selective attribute modification, time-specific appearance recall, and multi-object composition, in which each person's requested past appearance changes across requests. Experiments show that our framework more reliably preserves each person's identity while reproducing their requested past appearance than existing memory methods, under both explicit scene references and natural-language cues.
