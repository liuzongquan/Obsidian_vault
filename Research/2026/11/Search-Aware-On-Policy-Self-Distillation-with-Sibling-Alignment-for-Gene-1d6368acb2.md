---
title: "Search-Aware On-Policy Self-Distillation with Sibling Alignment for Generative Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01568"
tags: ["SA-OPSD", "生成式推荐", "自蒸馏"]
---

# Search-Aware On-Policy Self-Distillation with Sibling Alignment for Generative Recommendation

提出SA-OPSD，在束搜索状态上做在线自蒸馏，用演化边界采样和置信解耦分支蒸馏改进生成式推荐。

[阅读原文](https://arxiv.org/abs/2611.01568)

## 内容

arXiv:2611.01568v1 Announce Type: cross
Abstract: Generative recommendation retrieves items by autoregressively generating semantic IDs, typically via beam search. On-policy self-distillation (OPSD) enhances training supervision by transferring privileged self-teacher knowledge at student-generated states. However, beam-search retention depends on competition among prefixes: visited states differ in importance, and initially reliable decisions may approach the pruning boundary as training evolves. Moreover, conventional distribution matching couples target-token confidence with preferences among competing continuations, potentially weakening relational supervision when the self-teacher strongly favors the target. To address these challenges, we propose Search-Aware On-Policy Self-Distillation (SA-OPSD), a framework that transfers privileged self-teacher knowledge to the states visited during the student's own beam search. Specifically, we introduce Evolving-Boundary Sampling, which prioritizes search-critical states by considering both current pruning-boundary proximity and initial-reference retention-margin decline under a controlled distillation budget. Furthermore, we develop Confidence-Decoupled Branch Distillation, which separates target-probability calibration from informative sibling relations to better preserve the teacher's preferences among competing branches. Experiments on Industrial, Office, and Instruments demonstrate strong performance for SA-OPSD.
