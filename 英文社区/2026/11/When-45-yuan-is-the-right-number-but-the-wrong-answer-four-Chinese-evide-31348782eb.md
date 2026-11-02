---
title: "When 45 yuan is the right number but the wrong answer: four Chinese evidence-reading examples"
source: "Hugging Face Forums"
category: "英文社区"
score: 65
published: "2026-11-02T22:01:34+08:00"
link: "https://discuss.huggingface.co/t/when-45-yuan-is-the-right-number-but-the-wrong-answer-four-chinese-evidence-reading-examples/191345"
tags: ["检索问答", "证据类型", "JSONL数据集"]
---

# When 45 yuan is the right number but the wrong answer: four Chinese evidence-reading examples

作者发布4条中文估值证据问答JSONL示例，区分数值匹配与论断匹配。

[阅读原文](https://discuss.huggingface.co/t/when-45-yuan-is-the-right-number-but-the-wrong-answer-four-chinese-evidence-reading-examples/191345)

## 内容

I help maintain 估号参谋, a valuation tool for the PC game 梦幻西游 (Fantasy Westward Journey). We made a small Chinese reading exercise from one public historical report. It exposed a distinction I’d want to check in a retrieval-based QA system: matching the number and matching the claim are two different tests.

The report lists three comparable pairs of shoes at 35, 45 and 50 yuan. The median, 45, was used in the estimate. If the question is “What did the buyer pay for those shoes?”, **45 is an unsupported answer**. All three observations are asking prices. A second example goes the other way: there are three actual sales for comparable rings, but none has the target ring’s seal-accuracy stat. Their median is easy to calculate and still doesn’t establish a price for the target.

The [four JSONL records on the Hub](https://huggingface.co/datasets/zhangsan-ai-1027/mhxy-valuation-evidence-qa) include the Chinese question, reference answer, evidence type, and link to the public source. All four describe one case. They’re examples for inspecting answers by hand; they don’t support ranking models or estimating today’s prices.

A simple exercise is to give a model the relevant excerpt and question while holding back the reference answer. Check whether it (1) identifies whose item the price belongs to, (2) distinguishes a listing from a sale and an actual payment, and (3) leaves the amount unknown when the excerpt doesn’t establish it. For people annotating similar data, do you score the evidence type separately from the amount?

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/when-45-yuan-is-the-right-number-but-the-wrong-answer-four-chinese-evidence-reading-examples/191345)
