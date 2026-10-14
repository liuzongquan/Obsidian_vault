---
title: "GEO-Bench: Benchmarking Ranking Manipulation in Generative Engine Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.29107"
tags: ["GEO-Bench", "排名操纵", "生成引擎优化"]
---

# GEO-Bench: Benchmarking Ranking Manipulation in Generative Engine Optimization

提出GEO-Bench统一评估生成引擎优化排名操纵攻击，比较黑盒、白盒和C-SEO策略，发现有效性与隐蔽性存在权衡且访问模型不预测攻击强度。

[阅读原文](https://arxiv.org/abs/2605.29107)

## 内容

arXiv:2605.29107v3 Announce Type: replace-cross
Abstract: Large language models (LLMs) increasingly rank products, documents, and recommendations for user queries, which makes manipulating these rankings a growing concern for fairness and information integrity. Research on generative engine optimization (GEO) has produced many manipulation methods, but each is evaluated on its own dataset with its own metrics, so their relative strength and detectability stay unclear. We present GEO-Bench, a benchmark that evaluates GEO ranking-manipulation attacks under one protocol. It unifies black-box prompt-based attacks (TAP, Zero-Shot), white-box gradient-based attacks (STS, RAF, StealthRank), and ten white-hat C-SEO strategies. We score every method on five datasets against a fixed open-weight ranker (Llama-3.1-8B-Instruct), using metrics for both effectiveness (NRG, Success@{\alpha}, Promote@{\alpha}) and stealth (keyword violation rate, perplexity ratio). Our evaluation shows that effectiveness and stealth trade off across adversarial attacks, that black-box content rewriting matches or exceeds gradient-based attacks on rank promotion while producing more fluent text and can evade both keyword- and perplexity-based detection on some domains, and that the access model does not predict attack strength. By standardizing datasets, attack implementations, and metrics, GEO-Bench enables the first direct comparison across these attack paradigms and supports the development of detection methods.
