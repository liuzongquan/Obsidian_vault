---
title: "Beyond Truncation: When Can LLMs Safely Omit Generated Text?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08975"
tags: ["ELIDE", "解码省略", "蕴含许可"]
---

# Beyond Truncation: When Can LLMs Safely Omit Generated Text?

提出ELIDE在句界处仅省略被已展示文本蕴含的片段，优于等长截断但仍有59%省略有害。

[阅读原文](https://arxiv.org/abs/2611.08975)

## 内容

arXiv:2611.08975v2 Announce Type: replace
Abstract: Instruction-tuned large language models (LLMs) answer at greater length than a request needs. We ask whether a training-free controller inside the decoding loop can remove that surplus while preserving content, judged against the simplest possible baseline: truncating the model's own answer to the same length. An entropy-gated logits processor removes 25.5-34.9% of tokens on MT-Bench development questions and 19.9-34.2% on a sealed test split within pre-registered BERTScore non-inferiority margins, yet we prove and confirm by audit that its output is always a prefix of the unmodified answer: the saving is truncation. A survey of 23 training-free mechanism families finds none that selects content better than truncation without oracle labels. We therefore introduce Entailment-Licensed In-Decoding Elision (ELIDE), which, at each sentence boundary, withholds a span from the reader only when a natural-language inference model judges it entailed by the text already shown, while leaving the model's generation unchanged. ELIDE beats matched-length truncation on three model families, but reading 936 of its elisions on 670 public prompts shows that 59% harm the answer, a failure that no automatic measure detects. Scoping the licence to its discourse unit reduces the harmful share to about one elision in ten on two fresh tests.
