---
title: "Abstention is not Refusal, But It Affects Safety of Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35741"
tags: ["弃答方向", "安全拒答", "激活引导"]
---

# Abstention is not Refusal, But It Affects Safety of Large Language Models

研究发现认知弃答与安全拒答方向部分对齐，反向引导会提高对有害请求的回答率。

[阅读原文](https://arxiv.org/abs/2611.35741)

## 内容

arXiv:2611.35741v1 Announce Type: cross
Abstract: Large language models (LLMs) may decline a request because either answering would be unsafe (safety refusal) or they cannot answer it reliably (epistemic abstention). However, it remains unclear whether different forms of unanswerability share a common activation-space direction and whether this direction affects safety refusal. We extract benchmark-specific unanswerability directions from three datasets and use singular value decomposition to isolate their leading shared component. Across three model families, steering along this direction raises the judged epistemic-abstention rate to 0.78-1.00 on the extraction benchmarks and 0.88-0.93 on held-out TRIVIAQA. Reverse steering substantially suppresses abstention. The shared abstention direction and the safety-refusal direction are only partially aligned and elicit distinct response frames. Nevertheless, reverse steering along the abstention direction raises non-refusal on harmful prompts to 0.72-1.00: the model answers held-out harmful requests it would otherwise decline. Removing its projection onto the safety-refusal direction weakens this effect in two of three models but does not eliminate it. These results show that epistemic abstention and safety refusal are distinct but not interventionally independent: even representation edits derived from benign data can have cross-domain safety consequences.
