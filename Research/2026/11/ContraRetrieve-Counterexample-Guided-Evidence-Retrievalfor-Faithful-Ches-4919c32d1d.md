---
title: "ContraRetrieve: Counterexample-Guided Evidence Retrievalfor Faithful Chest Radiograph Reports"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36500"
tags: ["ContraRetrieve", "胸片报告", "反例检索"]
---

# ContraRetrieve: Counterexample-Guided Evidence Retrievalfor Faithful Chest Radiograph Reports

论文提出ContraRetrieve用反例检索与空间核验挑战拟生成发现，严重错误从每份1.100降至0.700，GREEN从0.400升至0.560。

[阅读原文](https://arxiv.org/abs/2611.36500)

## 内容

arXiv:2611.36500v1 Announce Type: new
Abstract: Retrieving similar radiology reports does not ensure that a generated report faithfully represents the patient image. We evaluated ContraRetrieve, a retrieval and verification framework that challenges proposed findings with counterexamples. Methods: The study used a 48,000-patient training/retrieval archive, separate validation and held-out partitions, and a 500-patient external evaluation set. We compared factual report errors, GREEN, and RadGraph F1 across five systems and examined error categories and design ablations. Results: ContraRetrieve reduced serious errors per report from 1.100 for the base generator to 0.700, while GREEN rose from 0.400 to 0.560 and RadGraph F1 from 0.277 to 0.352. In category-level adjudication, the total counted errors fell from 330 to 210, with 75 fewer false positive findings. Removing negative retrieval increased serious errors per report to 0.800. Interpretation: The findings associate counterexample-aware, spatially verified retrieval with fewer report-level factual errors in the evaluated setting, without establishing prospective clinical effectiveness.
