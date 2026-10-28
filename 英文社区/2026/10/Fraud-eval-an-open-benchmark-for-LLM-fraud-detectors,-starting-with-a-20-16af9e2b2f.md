---
title: "Fraud-eval: an open benchmark for LLM fraud detectors, starting with a 20-case smoke test"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-10-29T04:37:30+08:00"
link: "https://discuss.huggingface.co/t/fraud-eval-an-open-benchmark-for-llm-fraud-detectors-starting-with-a-20-case-smoke-test/191159"
tags: ["fraud-eval", "LLM欺诈检测", "基准测试"]
---

# Fraud-eval: an open benchmark for LLM fraud detectors, starting with a 20-case smoke test

作者开源 fraud-eval v0.1.0，含 20 个欺诈与正常案例、成本敏感指标及反事实评估模块，用于测试 LLM 欺诈检测器。

[阅读原文](https://discuss.huggingface.co/t/fraud-eval-an-open-benchmark-for-llm-fraud-detectors-starting-with-a-20-case-smoke-test/191159)

## 内容

Hi everyone, I am Rishabh. I work on fraud detection in production ML, and I kept hitting the same wall: everyone claims their LLM catches fraud, but nobody agrees on how to test that claim. Benchmarks built for chat or coding do not cover the world I live in: account takeovers, synthetic identities, refund scams, and the cases that hurt most in production, the legitimate users your model wrongly flags.

So I built fraud-eval, an open benchmark for evaluating LLM-based fraud and abuse detectors.

What is in v0.1.0:

* Curated attack packs: account takeover (4 cases), phishing lures (5), synthetic identity (4), refund scams (4), plus benign hard cases (3). 20 cases total, 13 fraud and 7 benign.
* Cost-aware metrics, because in fraud a false positive and a false negative do not cost the same.
* A counterfactual evaluation module for selective and delayed labels, the label problem that quietly corrupts most fraud evals.

The honest part: this is a smoke test, not a statistically powered benchmark. One case moves a pack rate by 20 to 33 points, and a simple keyword baseline averages just 5% detection across the packs, so there is real headroom here. I would rather ship a small honest benchmark than a big unverified one, and the full case set follows once it is verified.

Try it and break it:

* Dataset: [RishabhPande/fraud-eval · Datasets at Hugging Face](https://huggingface.co/datasets/RishabhPande/fraud-eval)
* Code and metric script: [GitHub - RishabhPande/fraud-eval · GitHub](https://github.com/RishabhPande/fraud-eval)

If you run a detector against it, I genuinely want your numbers, especially where it fails. Tell me which packs break and why, and I will fold that into the next version.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/fraud-eval-an-open-benchmark-for-llm-fraud-detectors-starting-with-a-20-case-smoke-test/191159)
