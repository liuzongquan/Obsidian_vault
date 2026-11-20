---
title: "Can Computation from Earlier Problems Help LLMs Solve New Ones?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.39394"
tags: ["STAIR", "跨问题复用", "KV重用"]
---

# Can Computation from Earlier Problems Help LLMs Solve New Ones?

用只读KV银行复用历史问题计算，仅训练1.2万参数，后轮准确率最高提升11.67点。

[阅读原文](https://arxiv.org/abs/2609.39394)

## 内容

arXiv:2609.39394v2 Announce Type: replace
Abstract: Large language models often solve independent problems in the same conversation. Can computation from earlier problems help them solve new ones? Preliminary experiments show that retained history can raise or lower later-turn accuracy, even within the same domain. To trace this effect, we hold each problem fixed and vary its preceding history. The resulting changes in the model's internal states contain a recurring, problem-dependent component. To improve reasoning with retained history, we introduce STAIR (Stale-Token Attention for Inter-query Reuse). It captures attention keys and values from earlier response generation in a read-only bank. STAIR learns to reflect current query vectors to redirect attention over this bank during prompt processing. The backbone and stored entries remain fixed; only 12,288 parameters are trained. Across three Qwen models and four reasoning benchmarks, STAIR improves average later-turn accuracy by up to 11.67 percentage points over the unmodified model with history. The math-trained Qwen3.5-9B controller also improves code generation on HumanEval+ without further training.
