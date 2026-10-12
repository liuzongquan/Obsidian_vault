---
title: "Do Prompt Optimizers Break Requirements They Are Not Scored On? A Preregistered Study"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13287"
tags: ["提示优化", "GEPA", "MIPROv2"]
---

# Do Prompt Optimizers Break Requirements They Are Not Scored On? A Preregistered Study

预注册研究显示GEPA等提示优化器会破坏未被评分的输出要求，引用有效性净回归10.7-41.6点。

[阅读原文](https://arxiv.org/abs/2610.13287)

## 内容

arXiv:2610.13287v1 Announce Type: new
Abstract: Prompt optimizers rewrite a prompt to raise one target metric, but prompts also state requirements the metric does not score, such as an output format, citations, or abstention. In a preregistered study, we run GEPA, MIPROv2, and TextGrad on HotpotQA, SQuAD 2.0, and IFEval and count per-item violations of unscored requirements with deterministic checks. By the preregistered criterion, all three optimizers produce regressions, substantially on HotpotQA, where net regression in citation validity reaches 10.7 to 41.6 points while exact match rises by 21 to 34 points. A post-hoc decomposition changes this reading. The optimized prompts elicit reasoning before the required JSON object, and under the 200-token output cap used throughout, 13.9% to 47.0% of responses end before any answer appears. Among parseable outputs, net regression is within 3 points of zero. With a 1,024-token cap, extraction failures disappear, content regression stays below 1 point, and exact match rises further. Two simple gates fail the preregistered criterion. The side effect is narrower than hypothesized: optimized prompts are more accurate and break an explicit output contract, and a lenient target metric does not show the cost.
