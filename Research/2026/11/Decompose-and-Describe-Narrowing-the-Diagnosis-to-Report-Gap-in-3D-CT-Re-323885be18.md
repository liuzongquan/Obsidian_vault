---
title: "Decompose and Describe: Narrowing the Diagnosis-to-Report Gap in 3D CT Report Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30458"
tags: ["DeCAD", "CT报告生成", "诊断分解"]
---

# Decompose and Describe: Narrowing the Diagnosis-to-Report Gap in 3D CT Report Generation

提出DeCAD分解CT诊断与区域描述，缩小诊断到报告差距，在CT-RATE和Merlin达SOTA。

[阅读原文](https://arxiv.org/abs/2611.30458)

## 内容

arXiv:2611.30458v1 Announce Type: new
Abstract: Automated 3D CT report generation could support radiology workflows, yet medical vision-language models (MedVLMs) often omit diagnostic findings from generated reports. We ask whether the diagnostic ability of these models carries over to free-form reporting. Across five MedVLMs, diagnostic VQA achieves higher macro-F1 than reports generated from the same CT studies and evaluated on the same disease categories. We call this task-dependent discrepancy the diagnosis-to-report gap. Conventional Report Adaptation improves reporting for most models but does not close the gap. To investigate and narrow it, we introduce DeCAD (Decompose CT Analysis and Describe), which progressively decomposes CT report generation at diagnostic, regional textual, and regional visual levels. The model identifies positive findings before writing a report, organizes diagnosis and description into regional tasks, and restricts each task to visual tokens from the corresponding region. Diagnostic and regional textual decomposition improve report-level diagnostic performance across the five MedVLMs, whereas regional visual decomposition provides limited additional gains. In a standard VLM without medical VQA pretraining, the first two levels remain effective; regional visual decomposition also provides further gains with a region-level contrastively pretrained encoder. Full DeCAD achieves state-of-the-art performance on CT-RATE and Merlin. Analyses show greater CT-token attention during diagnosis and higher recall of reference-positive findings in both the diagnostic output and final report than with Report Adaptation. These results show that explicitly organizing diagnosis improves diagnostic reporting and helps narrow the diagnosis-to-report gap.
