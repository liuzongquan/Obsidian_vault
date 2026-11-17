---
title: "Adversarial Concept Search: Predicting Compositional Errors From Feature Geometry"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.13934"
tags: ["表征几何", "组合泛化", "失败预测"]
---

# Adversarial Concept Search: Predicting Compositional Errors From Feature Geometry

利用LLM表征几何预测组合式失败：概念编码近正交时可组合，线性编码接近则产生干扰。

[阅读原文](https://arxiv.org/abs/2606.13934)

## 内容

arXiv:2606.13934v2 Announce Type: replace
Abstract: Humans cannot always intuit what scenarios are most challenging to LLMs. Hoping to capture challenging edge cases, developers either design problems to be difficult for humans or curate extensive benchmarks. What if we could instead anticipate which scenarios a model will fail on? In this paper, we use an LLM's representational geometry to predict which concept combinations it will fail on. We attribute this compositional failure to interference between salient features. In tasks that require systematic composition - toy programmatic settings, multihop reasoning, multilingual factual recall - we find that when a pair of concepts is encoded near-orthogonally, the model reliably composes them. When their linear encodings are close, producing interference, the model fails to compose them. Our method reliably anticipates failure modes across different compositional tasks, without evaluating specific inputs. These results lay the groundwork to use representational geometry to identify high-risk examples, construct targeted stress tests, and provide a scalable foundation for active learning in real-world deployment.
