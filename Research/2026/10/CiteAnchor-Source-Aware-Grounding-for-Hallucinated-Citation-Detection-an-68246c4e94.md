---
title: "CiteAnchor: Source-Aware Grounding for Hallucinated Citation Detection and Resolution"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30355"
tags: ["CiteAnchor", "引用幻觉", "CiteResolve"]
---

# CiteAnchor: Source-Aware Grounding for Hallucinated Citation Detection and Resolution

论文提出 CiteAnchor 源感知校验框架与 CiteResolve 基准，检测并解决幻觉引用。

[阅读原文](https://arxiv.org/abs/2610.30355)

## 内容

arXiv:2610.30355v1 Announce Type: new
Abstract: Hallucinated citations make it harder to trace sources and verify the evidence behind scientific claims. Detecting them is difficult because bibliographic records can be incomplete or differ across source types and publication versions. A plausible match alone neither validates the citation nor establishes its underlying source. We introduce CiteResolve, a benchmark of 423 real-world hallucinated citations annotated for source recoverability. We further propose CiteAnchor, a source-aware grounding framework that adapts retrieval and field-level verification to each source type and separately determines citation validity and whether a unique source can be recovered. On an existing detection benchmark, CiteAnchor achieves 0.841 F1 with GPT-5.6 Luna and 0.784 with an open-weight backbone, outperforming the baseline with the same backbones by 7.9 and 36.8 points. On CiteResolve, it achieves 74.7% and 70.7% end-to-end task success, outperforming the corresponding web search baselines by 16.3 and 65.3 percentage points. Our code and data are available at https://github.com/oldwizard7/CiteANCHOR\_code.
