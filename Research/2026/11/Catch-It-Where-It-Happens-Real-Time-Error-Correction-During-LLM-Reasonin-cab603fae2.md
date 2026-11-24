---
title: "Catch It Where It Happens: Real-Time Error Correction During LLM Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13107"
tags: ["LLM推理", "实时纠错", "符号验证"]
---

# Catch It Where It Happens: Real-Time Error Correction During LLM Reasoning

提出在线确定性验证，在LLM推理中实时检查步骤并就地纠错，ASyMoB准确率提升1.4-5.6点。

[阅读原文](https://arxiv.org/abs/2611.13107)

## 内容

arXiv:2611.13107v2 Announce Type: replace
Abstract: Large language models (LLMs) are increasingly trusted with mathematical, scientific and engineering work, yet their mistakes are often confidently written and hard to spot. A single wrong step tends to propagate, making the model waste inference tokens following a false premise. Existing safeguards either check only the final answer and restart from scratch, or rely on a verifier LLM that competes for GPU capacity and slows down response time. We propose online, deterministic verification: many kinds of reasoning steps can be validated by code, so a step can be verified in real time, as it is written, without any model call or GPU use. Whenever a check fails, we point out the mistake and let the model continue from the same spot. We demonstrate this approach on symbolic mathematics, where derivations already contain explicit expressions that a computer algebra system can check in milliseconds. Tested on the ASyMoB benchmark with three open-weights models, our online validation improves accuracy by 1.4-5.6 percentage points, corresponding to a 1.8-14.9% net reduction in incorrect answers, while increasing token usage by only 6-7%. Because the verifier is independent of the model, the approach complements progress in LLMs rather than competing with it: every new model can benefit immediately, and the benefit grows as deterministic checkers extend to more kinds of reasoning steps.
