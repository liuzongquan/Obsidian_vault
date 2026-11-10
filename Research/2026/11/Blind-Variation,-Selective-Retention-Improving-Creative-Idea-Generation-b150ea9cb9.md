---
title: "Blind Variation, Selective Retention: Improving Creative Idea Generation in AI Scientists"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12184"
tags: ["BVSR", "AI科学家", "创意生成"]
---

# Blind Variation, Selective Retention: Improving Creative Idea Generation in AI Scientists

论文借鉴盲变异选择性保留提出BVSR框架，探索阶段限制任务信息、再依据已验证结果筛选，在12项科学任务上提升提案原创性与效用。

[阅读原文](https://arxiv.org/abs/2611.12184)

## 内容

arXiv:2611.12184v1 Announce Type: new
Abstract: Scientific discovery requires ideas that are original, useful, and non-obvious. Yet AI scientists are typically given as much task information as possible during idea generation, which can anchor generation toward familiar approaches. Inspired by the cognitive framework of Blind Variation and Selective Retention (BVSR), we propose a discovery framework that separates these two roles of information: it generates proposals under deliberately limited task information to broaden exploration, then learns from proposals previously verified on the same task and their outcomes to retain promising candidates for costly empirical evaluation. We evaluate BVSR across five proposer models and 12 scientific tasks. Limiting task information substantially increases proposal originality and non-obviousness, and produces a larger share of highly creative and high-utility proposals than existing state-of-the-art prompting-based baselines. Learning from prior proposal outcomes on the task further improves candidate selection, discarding half of the candidates while retaining most top-performing proposals. When incorporated into existing AI-scientist workflows, BVSR achieves stronger discoveries across gene expression analysis, drug response prediction, anomaly detection, scaling law discovery, and brain activity prediction. These results suggest that effective AI scientists should use information differently across stages of discovery: constrain task-specific information during exploration while exploiting accumulated empirical experience on the task.
