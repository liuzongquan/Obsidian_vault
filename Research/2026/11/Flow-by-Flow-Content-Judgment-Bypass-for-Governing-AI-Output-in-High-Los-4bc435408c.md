---
title: "Flow-by-Flow:Content-Judgment Bypass for Governing AI Output in High-Loss Domains"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.07474"
tags: ["Flow-by-Flow", "AI治理", "审核负荷"]
---

# Flow-by-Flow:Content-Judgment Bypass for Governing AI Output in High-Loss Domains

提出以可计数特征定价监管负荷并设审核上限的Flow-by-Flow机制，在假设参数下将容量超载中位推迟三年。

[阅读原文](https://arxiv.org/abs/2608.07474)

## 内容

arXiv:2608.07474v3 Announce Type: replace
Abstract: Human review is a load-bearing safeguard in AI governance: oversight mandates such as Article 14 of the EU AI Act presume that accountable reviewers can scrutinize what they approve. In high-loss domains open to any submitter, such as patent examination, litigation and peer review, generative AI allows the number of submissions and the review effort each requires to grow faster than review capacity. This paper asks how institutions can keep this supervisory load within capacity without judging content, since content judgment either reintroduces hallucination risk or consumes scarce review capacity. Treating supervisory load as submission volume times per-item load, we show that if it grows at a compound rate while capacity grows linearly, capacity is exceeded in finite time; added capacity or one-off load reductions postpone exceedance only logarithmically, whereas lowering the growth rate postpones it hyperbolically. We then propose Flow-by-Flow, which prices supervisory load from countable features of submissions and caps the load admitted for review. We derive four requirements for any pathway that admits submissions beyond the cap and show that they can be met jointly, using identity-bound waiting as an existence proof whose ethical costs call for better implementations. In an uncertainty analysis under assumed parameter ranges, the design postpones capacity exceedance by a median of three years relative to supervision enhancement alone; the advantage is lost in most draws if its effect on load decays within about six years. Flow-by-Flow is therefore a mitigation that buys time for institutional adaptation, not a permanent remedy.
