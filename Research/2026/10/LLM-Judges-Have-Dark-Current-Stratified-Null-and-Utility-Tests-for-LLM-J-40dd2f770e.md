---
title: "LLM Judges Have Dark Current: Stratified Null and Utility Tests for LLM Judge Reliability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.15610"
tags: ["LLM评委", "暗电流", "可靠性测试"]
---

# LLM Judges Have Dark Current: Stratified Null and Utility Tests for LLM Judge Reliability

研究LLM评委在克隆比较中的暗电流偏好，提出分层零假设与效用测试，发现聚合通过可掩盖子集对齐弱。

[阅读原文](https://arxiv.org/abs/2606.15610)

## 内容

arXiv:2606.15610v2 Announce Type: replace-cross
Abstract: Passing an exact-clone null gate does not entail passing a matched target-selection utility gate. We call a non-tie preference between exact duplicates dark current. On 102 prespecified fresh RewardBench 2 rows, all four configuration--criterion cells report 0/102 clone preferences. Both neutral utility arms pass, but strict utility lower bounds of .539 and .745 miss the .75 working threshold. Conversely, re-evaluation of the same rows on two additional configurations yields a neutral gpt-oss utility pass with 2/102 clone preferences, leaving low-null behavior uncertified. A separately frozen 485-row extension passes both aggregate working gates under both criteria on one local raw-text configuration, yet strict Precise Instruction Following (Precise IF) alignment is 58/154 (.377). Thus matched null and utility results can diverge, and aggregate passage can coexist with weak subset alignment. Interpretation is conditional on the declared configurations, fixed source mixtures, source-label targets, and study-specific working models. The bounds are marginal, the subset rate is descriptive, and non-certification does not prove a defect.
