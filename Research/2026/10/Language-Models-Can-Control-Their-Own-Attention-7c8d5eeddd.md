---
title: "Language Models Can Control Their Own Attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.02737"
tags: ["Declarative Attention", "稀疏注意力", "KV缓存"]
---

# Language Models Can Control Their Own Attention

让模型在思维链中声明需关注的上下文区域，Gemma-4-31B与Qwen-3.6-27B分别减少45.8%、19.6%注意力token，精度仅降1.4/2.1个百分点。

[阅读原文](https://arxiv.org/abs/2609.02737)

## 内容

arXiv:2609.02737v2 Announce Type: replace-cross
Abstract: Language models spend most of their attention on a small fraction of context, yet they read the entire KV cache to find the few tokens that matter. If the user asks about a previous detail in a 1M-token conversation, global attention layers must scan the full context to generate each token of the reply. A prominent approach pre-selects relevant tokens via lightweight proxy scores, but this extrinsic scoring still incurs O(N) per step. We take an intrinsic approach motivated by the simple question: wouldn't the model already know which parts of the context are relevant? We introduce Declarative Attention (DA), a protocol that elicits the model to declare where it needs to attend within its chain-of-thought, partitioning generation into three modes: (full context), (a specific region), and (recent output only). The inference engine parses these declarations like tool calls and skips most of the KV cache read. Under zero-shot evaluation across 15 long-context tasks, DA on off-the-shelf models (Gemma-4-31B, Qwen-3.6-27B) reduces total attended tokens per response (45.8%, 19.6%), despite extra decoding steps, with modest accuracy drops (1.40pp, 2.10pp) that shrink with model scale. DA unlocks a new axis of sparse attention, with further potential under training-based methods. Code is available at https://github.com/itsnamgyu/declarative-attention.
