---
title: "LLM Polishing as Dynamic Range Compression of Social Signals"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38526"
tags: ["文字润色", "社交信号", "毒性感知"]
---

# LLM Polishing as Dynamic Range Compression of Social Signals

研究发现润色压缩了读者可感知的敌意与礼貌信号，每改写10%损失9.7%毒性信号。

[阅读原文](https://arxiv.org/abs/2611.38526)

## 内容

arXiv:2611.38526v1 Announce Type: new
Abstract: Writing assistants polish a growing share of everyday messages before they are read, rewriting them into fluent, courteous prose. Top-leading studies characterize the effect as homogenization, measured as reduced lexical and stylistic diversity of the text that leaves the sender. However, we find that a larger effect lies at the receiver: polishing compresses the signals from which a reader judges how hostile, rude, or distressed the sender is. Each ten percent of a message rewritten costs 9.7% of the toxicity signal a reader recovers and 7.8% of the politeness signal, against under 1% for irony, empathy, sentiment, and topic. More importantly, even a reader retrained on polished text recovers only 39% of the lost toxicity signal, because differently hostile messages become nearly the same text. Across six human-annotated social signals and four open-weight polishers, the loss concentrates on the most hostile and rudest messages and traces to the forms a polisher is asked to remove. Specifically, we introduce Mezzo, which models polishing as a channel from the sender's state to the reader's inference. When half of the senders polish, a toxicity ranking finds a hostile sender 73% of the time if they wrote unaided and 6% if they polished.
