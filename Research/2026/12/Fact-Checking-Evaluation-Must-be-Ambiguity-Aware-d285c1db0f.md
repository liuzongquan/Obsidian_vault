---
title: "Fact-Checking Evaluation Must be Ambiguity-Aware"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00503"
tags: ["事实核查评测", "歧义感知", "立场文章"]
---

# Fact-Checking Evaluation Must be Ambiguity-Aware

立场文章指出现有事实核查基准忽略问题歧义，提出歧义感知评测框架并做初步实验。

[阅读原文](https://arxiv.org/abs/2612.00503)

## 内容

arXiv:2612.00503v1 Announce Type: new
Abstract: Current fact-checking benchmarks evaluate systems as if every claim has a single correct label, even when the claim is vague, underspecified, or supported by conflicting evidence. Our position is that this practice is not merely incomplete but actively misleading. It rewards systems for matching benchmark labels while ignoring whether the verification task was well-posed in the first place. We argue that ambiguity must be evaluated explicitly, not hidden inside accuracy and F1 score. To support this position, we introduce an ambiguity-aware evaluation framework and pilot experiments that first measure how well-posed the claim-evidence pair is and then evaluate whether the model responds appropriately, with a clear verdict when warranted and with uncertainty, abstention, or clarification when the input is ambiguous. This evaluation is intended as a targeted proof of concept supporting our argument, rather than as comprehensive experimental validation.
