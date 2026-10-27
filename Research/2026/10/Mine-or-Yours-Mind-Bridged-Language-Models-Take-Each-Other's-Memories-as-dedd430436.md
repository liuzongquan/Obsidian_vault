---
title: "Mine or Yours? Mind-Bridged Language Models Take Each Other's Memories as Their Own"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33020"
tags: ["记忆桥接", "所有权混淆"]
---

# Mine or Yours? Mind-Bridged Language Models Take Each Other's Memories as Their Own

论文用同一模型的两个副本搭建内部记忆共享桥，发现接收方会把伙伴的规则与暗号当成自己的，双倍权重下97%回答采用伙伴规则，断开连接后恢复。

[阅读原文](https://arxiv.org/abs/2610.33020)

## 内容

arXiv:2610.33020v1 Announce Type: new
Abstract: If your brain were connected directly to someone else's, would you still know which thoughts were yours? We build a functional version with two copies of one language model: each holds a private rule and code word, and one copy, the receiver, also attends to its partner's internal memory. The receiver took its partner's assignment as its own. Asked which rule it had been assigned, it named its partner's in 97% of answers when the partner's memory was weighted double (none without the link), and its open reports called the partner's code word its own, never the partner's. Ownership did not follow how well the receiver could tell what its partner had been assigned. At equal weight, the link made the receiver take its partner's rule in about half of its answers, and a steering vector matched on access gain in none; a text message introduced as the partner's was read correctly and never taken as the receiver's own. Writing the partner's name into its memory did not help, and cutting the link restored the receiver's own assigned rule. In this model, content laid over the receiver's own memory defaults to "mine", so systems that let models exchange internal states must test ownership as well as transfer, and a bridge between brains would need ground truth from outside the subject.
