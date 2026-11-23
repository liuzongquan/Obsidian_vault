---
title: "Point-in-Time Encoders for Earnings Calls"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14325"
tags: ["财报电话会", "时点编码器", "前视偏差"]
---

# Point-in-Time Encoders for Earnings Calls

用41万余条财报电话训练逐年截止的编码器vintage，消除回测前视偏差并提升检索。

[阅读原文](https://arxiv.org/abs/2611.14325)

## 内容

arXiv:2611.14325v2 Announce Type: replace
Abstract: Text encoders turn earnings calls into vectors for search, for language models that answer from retrieved passages, and for forecasting models. A live retriever can use an encoder trained once on all available text, as finance retrievers are, but a backtest needs an encoder that read no text written after the date of each vector. To address this look-ahead bias, from 412,248 calls we train vintages under four pretraining recipes, with yearly cutoffs from 2010 to 2024, and each vintage reads only text dated on or before its cutoff. We then fine-tune each vintage on the question-answer pairs of the calls themselves. The vintages we train on calls alone, with 33.8M parameters, retrieve answers on held-out calls better than the general retrievers we tested in every test quarter. Their vectors also raise by about half the rank correlation between next-day returns and forecasts built from past returns and firm size. When each vintage continues the previous one, a later vintage retrieves better on earlier quarters than the vintage available at the time, and a point-in-time language model that answers from the passages the later vintage retrieves inherits the gain. The 2024 vintage of our families also forecasts earnings surprises better, although the interval of this gain includes zero on calls that no vintage read. It forecasts returns no better, so point-in-time vintages matter most for retrieval and little for forecasts of returns.
