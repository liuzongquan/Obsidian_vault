---
title: "Post-Reasoning: Improving the Performance of Non-Thinking Models at Negligible Cost"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.06165"
tags: ["Post-Reasoning", "后置推理", "15.57%提升"]
---

# Post-Reasoning: Improving the Performance of Non-Thinking Models at Negligible Cost

让模型先给答案再补理由，117个评测设置中84.6%提升，平均相对提升15.57%。

[阅读原文](https://arxiv.org/abs/2605.06165)

## 内容

arXiv:2605.06165v3 Announce Type: replace
Abstract: As the widespread adoption of Large Language Models (LLMs) accelerates, token consumption from intermediate reasoning traces increasingly contributes to inference latency and operational cost. Recent studies suggest that many real-world tasks require little to no explicit reasoning, with additional reasoning sometimes even degrading performance. In this work, we propose Post-Reasoning, a simple yet effective approach that improves instruction-tuned models by conditioning them to justify their answers after generating the final response. By design, it enables the final answer to be obtained with no reasoning tokens before the answer and with negligible latency and token cost, while still improving performance through simple instruction augmentation. We evaluate Post-Reasoning across 117 model benchmark settings spanning 13 open and proprietary models, 7 model families, and 9 diverse reasoning and knowledge-intensive benchmarks, including AMC, HMMT, GSM8K, GPQA, MMLU-Pro, and BIG-Bench Hard. Post-Reasoning improves performance in 84.62% of evaluated settings, achieving a mean relative improvement of 15.57%. Furthermore, we propose supervised post-reason tuning, which further improves performance in 91.11% of evaluated settings, and exceeds the prompt-based post-reasoning baseline by an average of 7.17%, demonstrating that post-reasoning can be effectively internalized through training. Ultimately, Post-Reasoning establishes a new performance ceiling for direct-answer capabilities.
