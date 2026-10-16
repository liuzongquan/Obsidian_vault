---
title: "When Does \"Post-Call\" Begin? An Availability Contract for Earnings-Call NLP Benchmarks"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21659"
tags: ["财报电话会", "时间对齐", "基准"]
---

# When Does "Post-Call" Begin? An Availability Contract for Earnings-Call NLP Benchmarks

提出可用性契约要求财报基准明示输入边界与结果起点，发现改用完成时刻代理会使9.4%的电话会收益符号翻转。

[阅读原文](https://arxiv.org/abs/2610.21659)

## 内容

arXiv:2610.21659v1 Announce Type: cross
Abstract: Corporate financial disclosures often unfold over time, with announcements, prepared remarks, and discussion spanning multiple high-frequency return intervals. Financial NLP benchmarks can therefore suffer from a within-event timing mismatch when the prediction target begins before the textual or audio input used by a model could be complete. Chronological train--test splits do not prevent this mismatch, because it occurs inside individual events rather than across samples. We introduce an Availability Contract, which requires a benchmark to state the input boundary, evidence for input availability, the outcome start, and the claims supported by that evidence. We apply this framework to 552 earnings calls from 24 firms. For each call, we hold the return endpoint fixed and compare the previous close, a documentary call-start proxy, and a completion proxy based on reconstructed audio end plus a stipulated processing allowance. At this baseline, moving from the call-start proxy to the completion proxy flips return signs for 9.4% of calls. Holding completion-clock cutpoints fixed, 28.3% change quintile. In an independent release-session analysis of a public earnings-call volatility benchmark, shifting before-market target windows forward by one trading session raises three-day mean squared error by 18.1-21.4% across four frozen prediction streams, while their point rankings remain unchanged. Together, the results show that labels and losses can depend materially on the declared outcome clock even when model rankings appear stable. The Availability Contract makes this assumption explicit and ties post-input claims to the available timing evidence.
