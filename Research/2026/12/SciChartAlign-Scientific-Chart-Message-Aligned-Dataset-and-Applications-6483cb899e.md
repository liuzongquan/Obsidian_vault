---
title: "SciChartAlign: Scientific Chart-Message Aligned Dataset and Applications"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41210"
tags: ["SciChartAlign", "图表数据集", "4342张图表"]
---

# SciChartAlign: Scientific Chart-Message Aligned Dataset and Applications

发布SciChartAlign，对4342张论文图表对齐数据表、可执行代码与作者结论，提升图表到表格抽取与解释。

[阅读原文](https://arxiv.org/abs/2611.41210)

## 内容

arXiv:2611.41210v1 Announce Type: new
Abstract: A scientific chart both represents experimental data and serves as evidence for the message an author draws from it, so a chart, the evidence needed to reconstruct it, and the author-written finding it supports form one unit. Existing resources align only part of that unit: a published chart is paired with a caption, a data table, or code, while the finding it supports is left outside the instance. To align the unit as a whole, we introduce SciChartAlign, a dataset of 4,342 charts from 2,336 published NLP papers that aligns each source chart and caption with a reconstructed data table, executable Python code, rendered chart, visual style metadata, and an author-written finding. Paper-native components are kept distinct from metadata proposed by three multimodal large language models and curated by human experts for visual fidelity and chart-finding consistency. External evaluation reproduces the curated rendered chart with 0.812 accuracy, and 83.19% of non-selected candidate findings are semantically covered by the curated finding. Across chart data extraction, chart explanation, and retrieval-augmented chart-to-code generation, dataset examples improve chart-to-table extraction and caption-style explanation, and retrieving findings together with code attains the highest LLMScore (0.7624) and the lowest execution error rate (0.1295). SciChartAlign thus aligns reproducible visual evidence with author-written messages in published NLP papers.
