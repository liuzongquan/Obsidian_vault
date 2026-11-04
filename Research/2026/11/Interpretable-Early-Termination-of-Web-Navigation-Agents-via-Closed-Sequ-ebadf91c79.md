---
title: "Interpretable Early Termination of Web Navigation Agents via Closed Sequential Pattern Mining"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04142"
tags: ["网页导航智能体", "早期终止", "序列模式挖掘"]
---

# Interpretable Early Termination of Web Navigation Agents via Closed Sequential Pattern Mining

用闭合序列模式挖掘构建可解释失败签名库，早期终止策略节省26.3% token且精度92%。

[阅读原文](https://arxiv.org/abs/2611.04142)

## 内容

arXiv:2611.04142v1 Announce Type: new
Abstract: Web navigation agents built on open-weight language models fail often and fail late, with most of the tokens spent after the trajectory has become unrecoverable. Recent work has shown that early termination is a viable cost-reduction strategy, but existing approaches produce opaque termination decisions that do not support diagnosis or human oversight. In this work we apply closed sequential pattern mining (BIDE+) to K-step prefixes of agent execution traces to produce a small, human-reviewable failure-signature library that organizes into a four-category failure taxonomy with associated repair recommendations. We use a multi-variant evaluation protocol that explicitly removes contamination artifacts (zero-step crashes and trivially separable single-step successes) so that reported detection accuracy reflects behavioral discrimination rather than trace-length distributions. We evaluate our methodology on 1,544 MiniWoB++ traces collected from three open-weight language models, achieving the best F1 at K=3 on the Exclude-errors configuration across eight methods (0.717), recovering 88% of test-set failures within three steps, and supporting an early-termination policy that saves 26.3% of tokens at 92% precision.
