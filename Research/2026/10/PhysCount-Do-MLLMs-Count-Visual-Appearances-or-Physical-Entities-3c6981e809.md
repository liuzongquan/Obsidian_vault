---
title: "PhysCount: Do MLLMs Count Visual Appearances or Physical Entities?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40530"
tags: ["PhysCount", "MLLM计数", "物理实体"]
---

# PhysCount: Do MLLMs Count Visual Appearances or Physical Entities?

构建PhysCount基准，区分视觉表观与物理实体计数，40个MLLM最强仅13.36%组全对。

[阅读原文](https://arxiv.org/abs/2610.40530)

## 内容

arXiv:2610.40530v1 Announce Type: new
Abstract: Images reveal appearances, but counting often asks about physical objects. A single entity may be visible directly, in several reflections, or through glass, so detecting every visible occurrence does not determine how many entities are present. Existing visual counting benchmarks rarely separate these two operations. We introduce PhysCount, a benchmark for evaluating whether multimodal large language models (MLLMs) can distinguish what appears in an image from what physically exists in the scene. PhysCount contains 546 real-world images and 4,595 human-written questions organized into 651 target-specific groups. For each group, annotators locate the relevant appearances, label how each is observed, and identify appearances of the same entity. Four complementary question families test the enumeration of appearances, the enumeration of physical entities, image-formation-specific counting, and appearance--entity correspondence. We measure both accuracy on each family and the proportion of groups answered entirely correctly. Across 40 MLLMs, counting visible appearances is substantially easier than recovering the identities that connect them. Even the strongest model answers every question correctly in only 13.36\% of groups. Performance declines when one entity produces many appearances or when its appearances cross observation modes. Higher image resolution improves access to visual evidence but brings limited gains in complete-group accuracy, whereas answering related questions jointly produces a marked improvement. These results expose a gap between recognizing what is visible and correctly recovering the physical entities behind those observations.
