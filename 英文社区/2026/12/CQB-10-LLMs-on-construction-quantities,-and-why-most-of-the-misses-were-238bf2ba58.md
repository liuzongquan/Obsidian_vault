---
title: "CQB: 10 LLMs on construction quantities, and why most of the misses were our prompts"
source: "Hugging Face Forums"
category: "英文社区"
score: 73
published: "2026-12-05T06:17:56+08:00"
link: "https://discuss.huggingface.co/t/cqb-10-llms-on-construction-quantities-and-why-most-of-the-misses-were-our-prompts/193116"
tags: ["CQB基准", "工程量问答", "提示词约定"]
---

# CQB: 10 LLMs on construction quantities, and why most of the misses were our prompts

用CQB基准测10个前沿LLM工程量问答，补全提示中的换算与取整约定后准确率升至92%以上。

[阅读原文](https://discuss.huggingface.co/t/cqb-10-llms-on-construction-quantities-and-why-most-of-the-misses-were-our-prompts/193116)

## 内容

We ran ten frontier LLMs closed book on the Construction Quantities Benchmark (CQB): one-line quantity questions taken from the test vectors of free construction calculators (“how many litres of primer”, “how many boxes of deck screws”, “how long a stair stringer”), each asked in metric and imperial. Temperature 0, a fixed wrapper asking for a final `ANSWER: <number> <unit>` line, 94 items × 2 systems = 188 requests per model.

**The first scores were 65–81%.** We then read every miss by hand. Of the 79 flagged item-system pairs, 60 were conventions the prompt never stated (a waste allowance, a density, a rounding rule, an end count) and 19 were broken items, e.g. one expected 0 kg because the calculator clamps a negative volume. Genuine arithmetic errors were the minority.

**The fix:** a new edition (`fb7b9e8613f1`, 3,589 items, CC BY 4.0) that writes every assumption and rounding rule into the prompt. The runner’s `carry` command kept every reply whose prompt was byte-identical and re-asked only the changed ones with the same settings.

| Model | New edition | Old edition |
| --- | --- | --- |
| Gemini 4 Hydrogen | 99.5% | 78.0% |
| Gemini 3.8 Flash | 98.9% | 80.0% |
| Claude Sonnet 5.5 | 98.4% | 77.5% |
| Grok 4.7 | 98.4% | 72.0% |
| Claude Opus 5.5 | 97.9% | 81.0% |
| GPT-5.6 | 97.9% | 76.0% |
| Gemini 4 Carbon | 97.3% | 80.5% |
| DeepSeek V4 Pro | 96.8% | 72.5% |
| Qwen4 Max | 96.8% | 74.5% |
| Llama 4 Maverick | 92.0% | 65.0% |

The Wilson 95% intervals of the top nine overlap, so their order is not significant. Mistral Large 4 is excluded: it never wrote an answer within any output budget we tried. One item is still contested (a stair stringer: most models give the straight diagonal, the calculator measures the board differently), and the next edition will state that convention.

A high score means agreement with these calculators and the conventions they state, not that a figure is right for a real building.

The runner is MIT and works with any OpenAI-compatible endpoint (AI Studio and OpenRouter built in), checks the dataset SHA-256, has a cost stop, and re-scores stored replies: [GitHub - Axelima/cqb-runner: Run the Construction Quantities Benchmark (CQB) on LLMs and mark the answers. Closed book, reproducible, MIT. · GitHub](https://github.com/Axelima/cqb-runner)  
Results with every raw reply: [AI Model Results on Construction Quantities](https://craftquantities.com/benchmark/leaderboard/)  
The data is also in the Craftquantities/craftquantities-open-data dataset on the Hub.

If you run a model we did not, or think an expected answer is wrong, please post it here.

2 posts - 2 participants

[Read full topic](https://discuss.huggingface.co/t/cqb-10-llms-on-construction-quantities-and-why-most-of-the-misses-were-our-prompts/193116)
