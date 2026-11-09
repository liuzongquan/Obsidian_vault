---
title: "Frame: Form-Restricted Authoring with Model-Based Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08921"
tags: ["Frame", "报告生成", "结构保持"]
---

# Frame: Form-Restricted Authoring with Model-Based Evaluation

论文提出形式受限报告生成任务与 FRAME 基准共 120 个实例，用结构相似度、覆盖率与忠实度三项人工验证指标评估五个模型。

[阅读原文](https://arxiv.org/abs/2611.08921)

## 内容

arXiv:2611.08921v1 Announce Type: new
Abstract: Many professional reports reuse the structure of prior editions while updating the content. We formalize this setting as form-restricted report generation: given a sample report and new grounding documents, generate a report that preserves the sample's form while accurately reflecting the new evidence. We introduce FRAME, a benchmark of 120 EDGAR- and arXiv-derived instances across Financial Quarterly, Financial Annual, Academic Simple, and Academic Complex categories, built with a temporal three-snapshot pipeline. We evaluate outputs with three human-validated metrics: structural similarity via semantic tree-edit distance, coverage via information unit recall, and faithfulness via claim-level grounding verification. Across five LLMs, open-source models nearly match proprietary models on structure but lag on coverage and faithfulness; all models perform better on financial than academic reports, and performance declines with longer outputs and more complex grounding.
