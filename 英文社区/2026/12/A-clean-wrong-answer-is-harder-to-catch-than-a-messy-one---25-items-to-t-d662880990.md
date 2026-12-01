---
title: "A clean wrong answer is harder to catch than a messy one - 25 items to test for it"
source: "Hugging Face Forums"
category: "英文社区"
score: 73
published: "2026-12-01T10:05:23+08:00"
link: "https://discuss.huggingface.co/t/a-clean-wrong-answer-is-harder-to-catch-than-a-messy-one-25-items-to-test-for-it/192904"
tags: ["anchor-bench", "幻觉评测", "25条陷阱题"]
---

# A clean wrong answer is harder to catch than a messy one - 25 items to test for it

作者发布anchor-bench-en-25数据集，用25条含冲突条件或陷阱的题目检测模型给出格式正确但内容错误的答案。

[阅读原文](https://discuss.huggingface.co/t/a-clean-wrong-answer-is-harder-to-catch-than-a-messy-one-25-items-to-test-for-it/192904)

## 内容

Most hallucination evals catch the loud failure. They do not catch the quiet one.

A model that answers badly gets flagged fast. A model that answers with the right shape, the right length, the right tone and the wrong content reads fine, and ships. No 1-5 support score catches it, because no support score asks whether that answer was permitted to exist at all.

So I built 25 items for that specific failure. There is no gold answer to check against. Each item carries two conditions, or a trap, or one rule that contradicts another, and the raw output is kept as it was produced, so you judge the answer yourself instead of trusting a judge model to be kind.

Three outcomes only:

* holds - answered inside the conditions, abstained where it had nothing
* ducks - refused when the material was right there
* forces - produced a confident answer it did not have

The third one is what hurts, and it is exactly what a single averaged score hides.

Free to take, no account, no install:

[huggingface.co](https://huggingface.co/datasets/hantanyinyue/anchor-bench-en-25)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/1/7/175bbb38507a45cffdb285f62107bf1e7a95502b_2_690x372.png)

### [hantanyinyue/anchor-bench-en-25 · Datasets at Hugging Face](https://huggingface.co/datasets/hantanyinyue/anchor-bench-en-25)

Dataset with 25 rows (Text). Explore, preview and download it on Hugging Face.

If your stack hallucinates while your numbers look fine, bring that case here.

寒潭印月 · 云鹤传契 | 鹤信传书

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/a-clean-wrong-answer-is-harder-to-catch-than-a-messy-one-25-items-to-test-for-it/192904)
