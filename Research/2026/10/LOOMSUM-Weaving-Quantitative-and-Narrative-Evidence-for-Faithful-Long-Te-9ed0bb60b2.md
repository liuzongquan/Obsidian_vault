---
title: "LOOMSUM: Weaving Quantitative and Narrative Evidence for Faithful Long Text-Table Summarization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.00241"
tags: ["LOOMSUM", "文本表格摘要", "忠实度"]
---

# LOOMSUM: Weaving Quantitative and Narrative Evidence for Faithful Long Text-Table Summarization

提出免训练LOOMSUM对齐长文本-表格证据，并引入表格接地忠实度指标TGF。

[阅读原文](https://arxiv.org/abs/2609.00241)

## 内容

arXiv:2609.00241v2 Announce Type: replace
Abstract: Long documents often distribute important information across extensive narrative passages and multiple tables, making faithful summarization particularly challenging. Existing methods may generate individually supported quantitative facts and analytical statements yet associate them incorrectly, producing quantitatively plausible yet analytically unfaithful summaries. In this work, we propose LOOMSUM, a training-free framework that extracts source-grounded atomic evidence, explicitly links table-derived facts with supporting narrative analyses, and plans the discourse structure before generation. We also introduce Table-Grounded Faithfulness (TGF), a claim-level metric that separately evaluates Numeric Grounding, Analysis Support, and Relation Consistency. Experiments on the text--table summarization benchmarks FINDSum and USTT show that LOOMSUM improves analytical faithfulness while maintaining strong summarization quality. Human evaluation finds positive component-level associations with the corresponding human judgments. Our Relation Consistency metric further shows stronger agreement with human relation judgments than generic factuality metrics, indicating that explicit cross-modal linking helps reduce errors in which supported quantities are paired with incorrect narrative interpretations. Together, these findings show that faithful long text--table summarization requires not only grounding individual facts, but also preserving the relations between them.
