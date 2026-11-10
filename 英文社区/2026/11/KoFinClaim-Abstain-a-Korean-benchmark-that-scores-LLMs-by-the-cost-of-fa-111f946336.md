---
title: "KoFinClaim-Abstain: a Korean benchmark that scores LLMs by the cost of false accepts on financial numbers"
source: "Hugging Face Forums"
category: "英文社区"
score: 78
published: "2026-11-10T09:25:37+08:00"
link: "https://discuss.huggingface.co/t/kofinclaim-abstain-a-korean-benchmark-that-scores-llms-by-the-cost-of-false-accepts-on-financial-numbers/191616"
tags: ["KoFinClaim-Abstain", "韩语基准", "误接受成本"]
---

# KoFinClaim-Abstain: a Korean benchmark that scores LLMs by the cost of false accepts on financial numbers

作者发布韩语金融数字主张基准 KoFinClaim-Abstain，500 条样本按误接受成本计分，并测试规则校验器将 Qwen3-14B 误接受从 46 降至 1。

[阅读原文](https://discuss.huggingface.co/t/kofinclaim-abstain-a-korean-benchmark-that-scores-llms-by-the-cost-of-false-accepts-on-financial-numbers/191616)

## 内容

Most LLM evals reward accuracy. In financial documents the expensive mistake is different: confirming a wrong number.

I built KoFinClaim-Abstain — 500 Korean numeric claims from fictional filings. For each claim + 2–4 evidence sentences, a system must accept, reject, or hand off to a human. Scoring is by cost: a false accept costs 10, a review costs 1.

Five open models answering alone passed 7–30% of wrong claims (EXAONE 3.5 7.8B: 36/500, Qwen3 8B: 149/500). Adding a rule-based checker that re-verifies quotes, numbers, units, periods and conflicts cut Qwen3-14B’s false accepts from 46 to 1 — in-sample, and at the price of sending many correct answers to review. Both caveats are in the card.

Answers were hash-sealed before any run. CC BY 4.0. Feedback on the scoring and the labels is welcome.

[huggingface.co](https://huggingface.co/datasets/jew123/KoFinClaim-Abstain)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/1/b/1b1bae90d536914c7638dcb67f18ef4be469ab46_2_690x372.png)

### [jew123/KoFinClaim-Abstain · Datasets at Hugging Face](https://huggingface.co/datasets/jew123/KoFinClaim-Abstain)

Dataset with 500 rows (Text). Explore, preview and download it on Hugging Face.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/kofinclaim-abstain-a-korean-benchmark-that-scores-llms-by-the-cost-of-false-accepts-on-financial-numbers/191616)
