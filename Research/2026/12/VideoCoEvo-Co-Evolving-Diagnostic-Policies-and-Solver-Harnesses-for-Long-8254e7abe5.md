---
title: "VideoCoEvo: Co-Evolving Diagnostic Policies and Solver Harnesses for Long-Video Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01732"
tags: ["VideoCoEvo", "长视频理解", "诊断策略"]
---

# VideoCoEvo: Co-Evolving Diagnostic Policies and Solver Harnesses for Long-Video Understanding

提出VideoCoEvo协同演化求解器与诊断策略，按失败轨迹修订harness；五个长视频基准平均准确率80.28%，较初始提升3.80点。

[阅读原文](https://arxiv.org/abs/2612.01732)

## 内容

arXiv:2612.01732v1 Announce Type: new
Abstract: Long-video question answering often requires locating relevant events and connecting information across video segments. An agent can make mistakes when searching for, retaining, or interpreting that information. As the execution harness improves, the causes of the remaining errors can change, making fixed diagnostic guidance less effective. We introduce VideoCoEvo, a framework that co-evolves the Solver harness and its diagnostic policy with frozen model weights. The Diagnostic Agent diagnoses individual failures from traces, groups them into issue cards by hypothesized mechanism, and provides guidance for targeted harness revisions. Paired validation measures error repairs, regressions, and inference API cost to select revisions. When harness evolution stalls, this feedback guides diagnostic policy refinement. Candidate policies are compared under matched conditions based on the harness revisions they produce. Across five long-video benchmarks, VideoCoEvo achieves 80.28% mean accuracy, improving over the initial harness, evolution with a fixed diagnostic policy, and direct editing from raw traces by 3.80, 1.30, and 2.05 percentage points, respectively. Over the first ten rounds, policy evolution yields more focused issue cards with stronger trace support and reduces the mean validation regression rate by 21.7% relative to a fixed policy at a similar repair rate on targeted failures.
