---
title: "Can LLMs Access their World Knowledge for Event Prediction?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19021"
tags: ["DescribeEvent", "事件预测", "LLM接口设计"]
---

# Can LLMs Access their World Knowledge for Event Prediction?

提出DescribeEvent基准（约15万事件、7数据集6领域），论证LLM事件预测的瓶颈在接口设计，加入事件描述与符号标签后性能显著提升。

[阅读原文](https://arxiv.org/abs/2610.19021)

## 内容

arXiv:2610.19021v1 Announce Type: new
Abstract: Recent work has questioned whether large language models (LLMs) can be useful for temporal event prediction. Despite vast pretrained world knowledge, LLMs often underperform simpler specialized models. We ask whether this knowledge is truly inaccessible, or whether current methods fail to present event prediction in a form LLMs can use. We argue for the latter and show that LLMs become effective event forecasters when the interface is designed around two choices. The first grounds each event in a natural-language description, and the second separates event semantics from the prediction space to prevent semantic bias from label associations. To test this, we introduce DescribeEvent, a benchmark of ~150K events across seven datasets and six domains with event-level descriptions. We find that capable LLMs substantially benefit from descriptions and symbolic labels, outperforming description-free variants and non-LLM baselines, while weaker models gain little. These results suggest that accessing LLM world knowledge for event prediction is an interface problem, and that event descriptions offer a practical way to elicit the knowledge LLMs already encode.
