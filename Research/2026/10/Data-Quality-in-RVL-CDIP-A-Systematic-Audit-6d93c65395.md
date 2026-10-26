---
title: "Data Quality in RVL-CDIP: A Systematic Audit"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32126"
tags: ["RVL-CDIP", "数据质量", "文档分类"]
---

# Data Quality in RVL-CDIP: A Systematic Audit

审计RVL-CDIP，发现约10.5%标签错误和35.2%测试集重复，并发布修正语料。

[阅读原文](https://arxiv.org/abs/2610.32126)

## 内容

arXiv:2610.32126v1 Announce Type: cross
Abstract: RVL-CDIP is the de facto standard benchmark for document classification, and reported accuracy on it is now 98.8%. In this paper, we audit RVL-CDIP for data quality issues and find that approximately 10.5% of its 400,000 documents have erroneous labels and that 35.2% of the test set has a duplicate or near-duplicate in the training set. Identification codes on the pages are sufficient to classify at 69% accuracy, and a state-of-the-art model loses 11 points without them. Image-only models trained on RVL-CDIP lose 16 to 28 points on documents from other sources, and the choice of OCR engine changes accuracy by 4.1 to 8.3 points. We find that nearly 16,000 RVL-CDIP documents contain sensitive personal data, and produce de-identified versions of these documents. We re-benchmark 25 models, and with all defects remediated, the 13 that we retrain are 0.9 to 2.9 points more accurate than in the original condition; the most accurate of them, LayoutLMv3, is 96.5% accurate. We release the corrected corpus, the annotations and the out-of-distribution data.
