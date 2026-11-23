---
title: "CodeReviewBench: An Automated Benchmark for Evaluating the Software Factory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26942"
tags: ["CodeReviewBench", "代码评审", "开发者偏好"]
---

# CodeReviewBench: An Automated Benchmark for Evaluating the Software Factory

论文提出CodeReviewBench，以开发者是否采纳建议作为信号，从GitHub事件流挖掘50万+已评判PR评估18个评审工具。

[阅读原文](https://arxiv.org/abs/2611.26942)

## 内容

arXiv:2611.26942v1 Announce Type: new
Abstract: As AI agents ship more code with minimal human oversight, code review becomes the critical quality-control checkpoint -- but one without a reliable, objective verifier: review quality is nuanced and ultimately a judgment call by the PR author. Existing benchmarks are structurally misaligned with this: annotators are third-party reviewers, like the bots they evaluate, not the PR authors who actually decide what to fix. They also rely on small, static issue sets that require full re-evaluation as tools update, limiting how frequently progress can be tracked. We introduce CodeReviewBench, built on a fundamentally different signal: revealed developer preferences -- if a developer acts on a bot's suggestion, we treat it as useful; if they ignore it, we do not. This signal is mined daily from the public GitHub event stream, yielding 500K+ judged PRs across 18 tools, and refreshes continuously as tools evolve. We validate the developer preference against an independent offline benchmark: the two agree on precision rankings and independently detect the same product updates within days of vendor releases. Together, these form the benchmark.
