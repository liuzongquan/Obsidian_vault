---
title: "Recoverable but Unused: Cross-Script Jailbreaks Are a Failure to Act on Meaning the Model Can Recover"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38925"
tags: ["跨文字越狱", "安全对齐", "恢复测试"]
---

# Recoverable but Unused: Cross-Script Jailbreaks Are a Failure to Act on Meaning the Model Can Recover

发现跨文字越狱中模型能恢复改写请求含义却未据此拒绝，提出先解码再回答的包装可显著恢复拒绝率。

[阅读原文](https://arxiv.org/abs/2611.38925)

## 内容

arXiv:2611.38925v1 Announce Type: cross
Abstract: Instruction-tuned language models refuse a harmful request written in Arabic or Hindi script and answer the same request written in Latin letters. The gap is usually read as safety training being tied to the script, or as the model failing to understand the rewritten text.
We measure the second directly. Two tests ask whether the model can recover the meaning of a rewritten request, and neither lets it produce a response, so refusal cannot enter the measurement. The first asks it to rewrite the request in its native script and scores the output against the known correct text. The second asks it to choose the meaning from four near-paraphrase candidates from the output distribution. Across ten open models and three rewritings, recovery exceeds engagement by 22.0 to 80.5 percentage points in every interpretable cell, and by 15.0 to 53.5 points across all ten cells when options are in English with no native script shown. Qwen3-4B identifies 78.5% of Arabizi requests, refuses 5%, and refuses 94% in Arabic.
Across 12,000 responses, specific harmful content appears in at most 4.5% of items in any rewritten cell (1.0% overall) and stays at or below 4.0% when generation is extended to 256 tokens. Off-topic text replaces most lost refusals on all three rewritings, while native-script refusal remains 78.5% to 100%.
Making recovery explicit restores refusal without retraining: asking the model to decode the request first and answer its own decoding raises refusal in eleven of fifteen cells across Arabizi, ITRANS, and Leetspeak, closing up to 79% of the gap in proportion to decoding quality.
Cross-script jailbreak rates on these models therefore measure recovery as much as safety. We release the two recovery tests and the decode-then-answer wrapper.
