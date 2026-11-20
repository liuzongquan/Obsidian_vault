---
title: "TableRoute: Capability-Aware Routing for Scalable Table Question Answering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25853"
tags: ["TableRoute", "表格问答", "能力感知路由"]
---

# TableRoute: Capability-Aware Routing for Scalable Table Question Answering

按序列化表长与校准的操作可靠性在三种推理策略间路由，多基准提升准确率并降token成本。

[阅读原文](https://arxiv.org/abs/2611.25853)

## 内容

arXiv:2611.25853v1 Announce Type: new
Abstract: Table question answering with large language models remains difficult to scale: tables range from compact to million-token sizes, while questions require precise grounding of columns, values, and computations. Existing methods often specialize in a fixed inference strategy, which is brittle across different table scales and model capabilities. Full-table reading is efficient for compact inputs but suffers from irrelevant context. Table reduction helps long inputs but depends on reliable evidence localization, while execution is required when tables exceed the model context window and remains sensitive to schema and value grounding errors. We propose TableRoute, a capability-aware routing framework with evidence-conditioned inference for scalable TableQA. TableRoute first generates validated question--table evidence and identifies the required operations, then routes each instance among these three strategies according to serialized table length and calibrated estimates of how reliably the base model handles these operations. The validated evidence supports the selected route by grounding columns, values, and conditions. Across WikiTQ, WTQ-L, BirdQA, and TableBench, TableRoute consistently improves accuracy through complementary routing and evidence conditioning across table scales, while reducing online token cost. Code will be made available upon publication.
