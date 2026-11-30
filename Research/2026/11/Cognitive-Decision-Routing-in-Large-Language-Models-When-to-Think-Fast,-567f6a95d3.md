---
title: "Cognitive Decision Routing in Large Language Models: When to Think Fast, When to Think Slow"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.16636"
tags: ["决策路由", "推理审查", "Gemma 4"]
---

# Cognitive Decision Routing in Large Language Models: When to Think Fast, When to Think Slow

研究LLM何时应快思或慢思，分析错误草稿在审查中被修复或放大的条件。

[阅读原文](https://arxiv.org/abs/2508.16636)

## 内容

arXiv:2508.16636v2 Announce Type: replace-cross
Abstract: When does more reasoning improve a model's answer? In matched probability questions, weak evidence does not reliably predict greater gains from longer reasoning. Once a draft exists, we ask when it helps a reviewer and when it makes a solvable problem harder. We independently edit the numerator, denominator, and proposed answer, vary whether a wrong answer agrees with the displayed calculation, and compare five actions under fixed budgets. Across 504 natural drafts, denominator errors dominate the wrong numeric answers, and executing the recorded operands overwrites nine of 13 right answers backed by a wrong pair. On a multistage ledger, Gemma 4 31B and Qwen3-8B produce valid answers yet often repeat corrupted operands despite being asked to re-extract them. The predefined comparison finds no reliable advantage of source over generic review on corrupted relative to exact states. Longer review prefixes let 31B preserve all 72 correct proposals with corrupted operands at 512 tokens. On questions that Qwen3-14B solves from scratch, Source Review finishes within 40 tokens and loses 61 of 63 correct proposals. Generic Review loses 7 at a 1,024-token cap on the same drafts. On separate count questions, single generation produces a large source-review advantage entirely through answer completion. These experiments distinguish information available for reuse, errors introduced or repaired during review, and whether an answer is delivered within budget.
