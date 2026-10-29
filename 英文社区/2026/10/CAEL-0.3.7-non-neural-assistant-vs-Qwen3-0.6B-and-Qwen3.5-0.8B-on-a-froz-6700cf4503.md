---
title: "CAEL 0.3.7: non-neural assistant vs Qwen3-0.6B and Qwen3.5-0.8B on a frozen 80-item test"
source: "Hugging Face Forums"
category: "英文社区"
score: 68
published: "2026-10-29T23:42:45+08:00"
link: "https://discuss.huggingface.co/t/cael-0-3-7-non-neural-assistant-vs-qwen3-0-6b-and-qwen3-5-0-8b-on-a-frozen-80-item-test/191215"
tags: ["CAEL 0.3.7", "元胞自动机", "小模型对比"]
---

# CAEL 0.3.7: non-neural assistant vs Qwen3-0.6B and Qwen3.5-0.8B on a frozen 80-item test

作者在冻结 80 题测试上对比非神经网络助手 CAEL 0.3.7 与 Qwen3-0.6B、Qwen3.5-0.8B，得分 57/43/41。

[阅读原文](https://discuss.huggingface.co/t/cael-0-3-7-non-neural-assistant-vs-qwen3-0-6b-and-qwen3-5-0-8b-on-a-frozen-80-item-test/191215)

## 内容

CAEL 0.3.7 is out. It’s a CPU assistant with no neural network, built on an integer cellular automaton plus symbolic, counting and retrieval engines.

I compared it with two small Qwen models on a frozen 80-item test (20 each for memory, conversation, Python and controls). The Qwens ran from their official pinned revisions with non-thinking templates and recommended sampling. Reviewed totals:

* CAEL 0.3.7: 57/80
* Qwen/Qwen3-0.6B: 43/80
* Qwen/Qwen3.5-0.8B: 41/80

By category, CAEL leads on memory (16 vs 8 / 12) and functional Python (15/18 vs 6/18 / 3/18). Qwen leads on conversation (10 vs 13 / 14).

Caveats: an AI coding agent wrote the test items, which overlap CAEL’s development areas, and I reviewed the answers myself, unblinded. The pre-review automatic scores were 54/43/42. On a broader 400-conversation test, Qwen3.5-0.8B leads 181 to 121. This is a scoped result, not a leaderboard claim.

All replies, grades, settings and an offline replay script: [CAEL/benchmarks/cael\_cmp\_r2\_20261028 at v0.3.7 · Vovala14/CAEL · GitHub](https://github.com/Vovala14/CAEL/tree/v0.3.7/benchmarks/cael_cmp_r2_20261028)

CAEL’s NNAI-Bench row on [Non-Neural AI Leaderboard - a Hugging Face Space by vynly](https://huggingface.co/spaces/vynly/non-neural-ai-leaderboard) is still 0.3.1 (68.11%, marked test-adapted). 0.3.7 hasn’t been run there yet.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/cael-0-3-7-non-neural-assistant-vs-qwen3-0-6b-and-qwen3-5-0-8b-on-a-frozen-80-item-test/191215)
