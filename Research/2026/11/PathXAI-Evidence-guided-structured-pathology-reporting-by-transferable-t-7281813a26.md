---
title: "PathXAI: Evidence-guided structured pathology reporting by transferable tissue segmentation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09117"
tags: ["PathXAI", "病理报告", "组织分割"]
---

# PathXAI: Evidence-guided structured pathology reporting by transferable tissue segmentation

PathXAI用分割得到的组织成分信息引导H&E图像的结构化病理报告生成，诊断与形态一致率优于基线。

[阅读原文](https://arxiv.org/abs/2611.09117)

## 内容

arXiv:2611.09117v1 Announce Type: cross
Abstract: Pathology reporting requires translating tissue observations across regions and slides into specific diagnoses and supporting morphological descriptions. However, the use of explicit tissue-composition measurements to guide H&E-based report generation remains underexplored. Thus, we developed PathXAI, which combines segmentation-derived tissue information with H&E images and optional domain knowledge to guide diagnostic reasoning, targeted reinspection and structured report writing. Its segmentation component exceeded baselines in mean Dice on internal and external tests. In automated report evaluation on 1,200 public and 151 private cases, PathXAI achieved higher agreement with reference diagnoses and documented morphology than the H&E-based comparators. On the public evaluation cohort, PathXAI-Report exceeded Qwen + H&E in cancer family match rate by 4.4 percentage points and in finding F1 by 5.7 percentage points. PathXAI generates evidence-linked reports with a self-hosted pretrained vision-language model, without updating its weights.
