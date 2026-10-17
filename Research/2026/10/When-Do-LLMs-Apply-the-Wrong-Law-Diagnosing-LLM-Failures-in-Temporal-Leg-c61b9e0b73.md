---
title: "When Do LLMs Apply the Wrong Law? Diagnosing LLM Failures in Temporal Legal Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.14610"
tags: ["TALD-Bench", "时间法律推理", "新旧法适用"]
---

# When Do LLMs Apply the Wrong Law? Diagnosing LLM Failures in Temporal Legal Reasoning

提出时效适用法判定任务与5.2万份判决基准，发现LLM强烈偏向新法，旧法案例准确率不足25%。

[阅读原文](https://arxiv.org/abs/2608.14610)

## 内容

arXiv:2608.14610v2 Announce Type: replace
Abstract: Legal reasoning requires identifying which version of a statute applies to a case, typically based on when the legally relevant events occurred rather than when the case is adjudicated. Yet whether large language models (LLMs) can reliably perform such temporal legal reasoning remains largely unexplored. We formalize this task as Temporal Applicable-Law Determination (TALD), and construct a TALD-Bench, a benchmark of 51,956 Chinese civil judgments spanning the enactment of the Civil Code. Evaluating nine advanced LLMs, we identify three key findings. First, models exhibit a strong bias toward newer law, achieving over 70% accuracy on new-law cases but below 25% on old-law cases. Second, models demonstrate substantial knowledge of statutory versions and temporal-effect rules, yet struggle to apply this knowledge to cases. Stronger general reasoning performance does not consistently translate into better TALD accuracy, whereas temporal-law hints yield substantial improvements, suggesting a bottleneck in how models deploy their existing capabilities. Third, temporal-law hints also increase uncertainty during statutory-version reasoning, suggesting that they may help models reconsider their default preference for newer law. Our findings highlight the importance of adapting how LLMs apply existing capabilities, rather than relying solely on improvements in legal knowledge or general reasoning.
