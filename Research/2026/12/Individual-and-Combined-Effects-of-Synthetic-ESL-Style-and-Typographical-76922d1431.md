---
title: "Individual and Combined Effects of Synthetic ESL-Style and Typographical Variation on LLM Performance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.04723"
tags: ["ESL变体", "拼写扰动", "鲁棒性"]
---

# Individual and Combined Effects of Synthetic ESL-Style and Typographical Variation on LLM Performance

比较ESL式改写与拼写错误对LLM的影响，发现组合扰动通常造成更大且非简单可加的分数下降。

[阅读原文](https://arxiv.org/abs/2604.04723)

## 内容

arXiv:2604.04723v2 Announce Type: replace-cross
Abstract: Large language model (LLM) benchmarks often use clean benchmark English prompts. In practice, prompts may vary in grammar, word order, word choice, and spelling, and several forms of variation may occur together. Previous studies have usually examined English-as-a-second-language (ESL)-style variation and typographical errors separately. We ask whether robustness to either transformation describes model behavior when the two occur together. We evaluate four instruction-tuned models on six closed- and open-ended benchmarks under four matched conditions: clean benchmark English, synthetic first-language-informed ESL-style variation, typographical perturbation, and their combination. We also assess whether sampled transformations preserve the original task and compare automated evaluations with human judgments. The combined condition generally produces larger score decreases than either isolated condition. Its relation to the sum of the isolated effects varies across tasks and models. Closed-ended benchmarks are typically close to additive or subadditive, whereas open-ended benchmarks show greater variation across models and evaluation protocols. These findings show that robustness scores should be interpreted in the context of the inputs and evaluation procedures that produced them. Claims about model reliability should be limited to the conditions tested. Studies using synthetic transformations or automated scoring should show that the task is preserved and that the scoring procedure supports the intended interpretation.
