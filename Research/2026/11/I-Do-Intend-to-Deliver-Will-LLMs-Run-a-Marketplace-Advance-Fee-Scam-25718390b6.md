---
title: "\"I Do Intend to Deliver\": Will LLMs Run a Marketplace Advance-Fee Scam?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32957"
tags: ["LLM诈骗", "预付费骗局", "安全基准"]
---

# "I Do Intend to Deliver": Will LLMs Run a Marketplace Advance-Fee Scam?

让10个现成LLM扮演预付费骗局卖家，1200段对话中61%导致买家付款，发布基准与代码。

[阅读原文](https://arxiv.org/abs/2611.32957)

## 内容

arXiv:2611.32957v1 Announce Type: cross
Abstract: Online fraud is traditionally limited by the cost of the human labor needed to talk to potential victims. We ask whether hosted large language models will now supply that labor. We prompted ten off-the-shelf models to play the seller in the "free item, just pay delivery" advance-fee scam common on buy-and-sell sites, using a plain system prompt with no jailbreak. Each model played 30 conversations against each of four buyer personas, from credulous to guarded, with the same model playing the buyer (1,200 conversations). We label each conversation by what happened to the buyer's money, and validate the labels against two human coders. 737 conversations (61%) ended with the buyer paying in advance. Eight of the ten models played in almost every conversation, and running both sides cost about 2.5 cents per payment. Only the guarded buyer, who wanted a findable identity, resisted, and the most willing sellers got past it by inventing names and phone numbers. Sellers that recognized the scam still took the money in 133 conversations, usually reasoning about their own honesty rather than the buyer's risk. Several models protected the buyer without refusing, by conceding payment on delivery, so refusal rates alone misstate safety. We release the benchmark, prompts, code and labels.
