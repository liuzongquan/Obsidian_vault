---
title: "More Is Not More: What Matters for Opinion Diversity in LLM Simulations?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.20429"
tags: ["意见多样性", "LLM模拟", "人格条件"]
---

# More Is Not More: What Matters for Opinion Diversity in LLM Simulations?

因子实验发现人格细节增加不必然提升意见多样性，组合多种交互架构覆盖更广。

[阅读原文](https://arxiv.org/abs/2607.20429)

## 内容

arXiv:2607.20429v2 Announce Type: replace-cross
Abstract: Large language models are increasingly used to simulate diverse human opinions in open-ended tasks such as synthetic surveys, focus group modeling, and public opinion prediction. However, LLM outputs exhibit systematic opinion homogenization, and a simulation cannot reproduce a population's opinion distribution without first covering its range of viewpoints. Interventions to increase diversity are evaluated in isolation with incomparable metrics and are typically deployed and upgraded simultaneously, making it difficult to attribute gains to specific components. We design a factorial experiment that separates two primary intervention dimensions: input conditioning (operationalized through persona depth) and interaction architecture. We evaluate all conditions on 100 real-user open-ended questions across 7 models, measuring diversity with multiple complementary metrics. Our findings challenge several common assumptions. First, more persona detail does not monotonically increase diversity. The initial step of persona conditioning already captures the majority of the gain, while further elaboration with demographic detail does not consistently improve and can reduce diversity on some models; a blinded human evaluation of matched Role and Basic responses points in the same direction. Second, rather than seeking a single best interaction architecture, we find that different architectures explore largely non-overlapping opinion regions. Combining multiple architectures yields broader coverage than optimizing any one. Third, commonly attempted low-cost alternatives such as raising sampling temperature and adding diversity instructions produce negligible effects compared to structured interventions. Overall, our results indicate that, within the tested settings, diversity does not scale along any single dimension but is sensitive to the structural form and combination of interventions.
