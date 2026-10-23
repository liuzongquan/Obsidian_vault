---
title: "JusticeAxis: Benchmarking Legal Judgment between Rigid Rule Application and Ungrounded Discretion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.00353"
tags: ["JusticeAxis", "法律判决", "JusticeAgent"]
---

# JusticeAxis: Benchmarking Legal Judgment between Rigid Rule Application and Ungrounded Discretion

JusticeAxis收录18国256例真实刑事案件与律师撰写判决，并提出JusticeAgent评测规则适用与裁量平衡。

[阅读原文](https://arxiv.org/abs/2610.00353)

## 内容

arXiv:2610.00353v2 Announce Type: replace
Abstract: A sound judgment applies the law to established facts and weighs the circumstances in which they arose. However, existing methods swing between rigid statute matching and ungrounded discretion, benchmarks score a label or a rubric, and the experience that would supply the balance stays unverified. We formalize legal judgment as a reference-anchored task, whose object is a single decision that stays tied to the statute and to the circumstances at once. We introduce JusticeAxis, 256 real-world criminal cases from 18 countries with audio, image, and text evidence, and three lawyer-written judgments for every case: the recorded one and one for each failure. We further propose JusticeAgent, a harness whose element agents establish the facts and whose judge agent applies the law under skills carrying experience of the circumstances. Skills are distilled from execution trajectories and admitted only under Bayesian credible bounds. Experiments show that failure turns direction with scale: open-weight backbones drift to unsupported grounds, frontier models to the statutory default. We further verify that JusticeAgent, as a simple yet effective plugin, carries a frozen open-weight backbone to commercial level. Project resources are available at https://github.com/beita6969/JusticeAxis.
