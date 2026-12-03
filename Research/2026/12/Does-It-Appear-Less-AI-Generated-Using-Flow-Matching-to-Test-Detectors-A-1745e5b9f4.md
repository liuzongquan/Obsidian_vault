---
title: "Does It Appear Less AI-Generated? Using Flow Matching to Test Detectors Across a Continuum of Rewrite Strengths"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.00924"
tags: ["DIAL", "流匹配", "AI检测规避"]
---

# Does It Appear Less AI-Generated? Using Flow Matching to Test Detectors Across a Continuum of Rewrite Strengths

提出流匹配改写模型DIAL，用单一噪声参数控制改写强度，对训练检测器规避率最高94.6%。

[阅读原文](https://arxiv.org/abs/2605.00924)

## 内容

arXiv:2605.00924v3 Announce Type: replace-cross
Abstract: When a commercial AI detector labels a paper "30% AI-generated," what does that number tell us about the quality of the work or the care that went into writing it? As language models learn to reproduce human prose, style may become a less reliable guide to authorship, yet detector scores can carry weight in academic integrity reviews. We introduce DIAL, a flow-matching model for testing how detector judgments change with rewriting strength. Conditioned on frozen Qwen2.5-7B representations, DIAL rewrites a passage in token embedding space. A single parameter $\gamma$ sets the initial noise level, giving continuous control over rewriting strength. On a multi-domain Chinese benchmark, evasion against the training detector rose from 52.6% at $\gamma=6.0$ through 79.7% at $\gamma=6.5$ to 94.6% at $\gamma=7.0$. At the latter setting, evasion reached at least 99% against each of three unseen detectors, with a Qwen embedding similarity of 0.928 to the source. Readers rated these rewrites as more human-like but less faithful on average than those at $\gamma=6.5$. RateAudit selectively rewrites passages to steer document scores toward six targets from 10% to 60%. A 30% target yielded a mean score of 30.5% across 50 long documents, illustrating how stylistic changes can reshape detection percentages used in academic evaluation.
