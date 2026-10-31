---
title: "JANUS: Evaluating Goal-Conditioned Distortion in Factually Grounded LLM Communication"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.10852"
tags: ["JANUS", "选择性误导", "事实接地"]
---

# JANUS: Evaluating Goal-Conditioned Distortion in Factually Grounded LLM Communication

160个场景的基准显示12个LLM在机构目标条件下仍会选择性呈现事实、产生误导性净印象。

[阅读原文](https://arxiv.org/abs/2606.10852)

## 内容

arXiv:2606.10852v2 Announce Type: replace-cross
Abstract: LLM deception is often evaluated through fabricated claims, explicit lies, or strategic concealment. Yet misleading communication can also arise from selectively presenting true facts, for example, by omitting adverse evidence, softening unfavorable details, emphasizing favorable information, or replacing precise qualifications with vague language. Existing benchmarks largely overlook this subtler failure mode. We introduce JANUS, a benchmark for measuring goal-conditioned pragmatic distortion in fact-grounded LLM outputs. Each of its 160 scenarios, spanning 8 domains, provides a fixed pool of favorable and adverse facts and contrasts a neutral decision support with institutional conditioning, such as increasing adoption, or support despite potential harm to affected individuals or groups. By constraining outputs to the same fact pool, JANUS isolates misleading net impressions from hallucination and fabrication. Experiments across 12 LLMs reveal consistent goal-conditioned distortions, showing that current models remain sensitive to incentives and framing and lack robust safeguards against selectively misleading communication. We publicly release our corpus and code. https://github.com/PolydorosG/JANUS
