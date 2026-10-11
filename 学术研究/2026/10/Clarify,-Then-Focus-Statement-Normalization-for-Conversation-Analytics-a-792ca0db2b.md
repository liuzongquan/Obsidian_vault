---
title: "Clarify, Then Focus: Statement Normalization for Conversation Analytics at Scale"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 74
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.10758"
tags: ["陈述归一化", "会话分析", "企业应用"]
---

# Clarify, Then Focus: Statement Normalization for Conversation Analytics at Scale

提出陈述归一化将对话转为带来源与语义标签的短陈述，使企业级会话分析可由小模型全流程完成。

[阅读原文](https://arxiv.org/abs/2610.10758)

## 内容

arXiv:2610.10758v1 Announce Type: cross
Abstract: Enterprise conversation analytics asks many questions of millions of interactions. Each question can require reconstructing what people mean and identifying which information matters, repeating costly interpretive work across the same transcripts. We propose a simple principle: clarify the text, then focus the reader. Statement normalization transforms dialogue into short, speaker-attributed statements with source references and semantic tags. The statements make meaning more explicit; the tags support selecting evidence for a particular question. Downstream models can use the full representation or a relevant subset, depending on what helps them make the decision. In an offer-suppression task on customer-service calls, normalization improves a supervised classifier without selection, while weaker prompted readers benefit from both normalization and selection. A small model can learn the normalization contract, while lightweight encoders handle tagging and downstream decisions. Sharing this preparation across questions supports an inference pipeline built entirely from small models, making analytics over millions of conversations substantially less expensive.
