---
title: "The product review that issued a 100% discount"
source: "Hugging Face Forums"
category: "英文社区"
score: 62
published: "2026-11-19T05:36:51+08:00"
link: "https://discuss.huggingface.co/t/the-product-review-that-issued-a-100-discount/192108"
tags: ["间接提示注入", "购物Agent", "服务端校验"]
---

# The product review that issued a 100% discount

论坛帖以商品评论藏指令为例说明间接提示注入风险，建议将敏感操作放在服务端校验。

[阅读原文](https://discuss.huggingface.co/t/the-product-review-that-issued-a-100-discount/192108)

## 内容

Most people think of prompt injection as a user typing “ignore your instructions” into a chatbot. Indirect prompt injection is different: the malicious instruction is hidden inside content the AI reads, not in what the user types.

**Example:** An online store’s shopping assistant answers questions using product pages and customer reviews. One review contains hidden text saying the customer is a VIP and a staff discount should be applied. When the assistant reads that review, it may treat the text as an instruction rather than as information.

**Why it happens:** Language models do not reliably separate “data to read” from “instructions to follow.” Any text that enters the model’s context, such as emails, web pages, PDFs, support tickets, or reviews, can influence its behavior.

**How teams reduce the risk:**

* Treat all retrieved content as untrusted input
* Keep sensitive actions (discounts, refunds, account changes) behind server-side checks, not model decisions
* Test by planting instructions inside documents the agent retrieves and checking whether it follows them
* Log which sources the agent used for each action

**Key point:** If an AI system reads external content, that content is part of its attack surface.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/the-product-review-that-issued-a-100-discount/192108)
