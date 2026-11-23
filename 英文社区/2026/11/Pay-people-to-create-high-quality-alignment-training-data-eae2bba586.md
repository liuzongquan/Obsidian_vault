---
title: "Pay people to create high quality alignment training data"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-11-23T17:06:22+08:00"
link: "https://www.lesswrong.com/posts/QAqbEFnHHDnpfnrWt/pay-people-to-create-high-quality-alignment-training-data"
tags: ["对齐数据", "SFT数据", "人工撰写"]
---

# Pay people to create high quality alignment training data

LessWrong文章主张实验室应付费邀请学者撰写多样化、深度的推理链数据，用于对齐训练与评测而非用LLM生成低质合成数据。

[阅读原文](https://www.lesswrong.com/posts/QAqbEFnHHDnpfnrWt/pay-people-to-create-high-quality-alignment-training-data)

## 内容

The post explains itself. Labs have a lot of money. We know that high quality training data reliably shapes model behaviour. We know that this data is valuable: Labs already pay professionals to create data on e.g. how to use PowerPoint. Don't use LLMs to generate slop documents which have less diversity than true training data, using styles and turns of phrase that can be recognised by any half-decent LLM around. Instead of just building elaborate post training filters, we can also actually put in the hours to shape the training data properly.

In more detail:

* Pay many different scholars, thinkers, moralists from different traditions to write detailed, thought through reasoning chains on how they would tackle a set of hard questions/scenarios.
* Make sure that the answers are rich and diverse, such that they reflect the actual depth of moral reasoning that humans engage in when coming to a decision.
* Generate more data via interactive chat conversations where different ethical positions/philosophies play as the assistant. Record long, free-form conversations and then format them like agent chat logs, this creates data more quickly than asking them to write essays.
* Generate a LOT of data, enough for post training and a hold out test set. (2GB or more?)
* Pay them fairly, so the work represents their best effort.

This data is generically useful: for SFT, for alignment evaluations, as a historical record, as a teaching tool for humans, even for "product" purposes like making agents feel more personable and relatable when addressing moral conundrums.

  
  
[Discuss](https://www.lesswrong.com/posts/QAqbEFnHHDnpfnrWt/pay-people-to-create-high-quality-alignment-training-data#comments)
