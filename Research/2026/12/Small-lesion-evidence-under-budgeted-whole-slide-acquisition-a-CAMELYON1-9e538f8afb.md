---
title: "Small-lesion evidence under budgeted whole-slide acquisition: a CAMELYON17 audit with held-out centres"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38045"
tags: ["CAMELYON17", "切片采集", "小病灶"]
---

# Small-lesion evidence under budgeted whole-slide acquisition: a CAMELYON17 audit with held-out centres

在CAMELYON17五中心492张切片审计低成本切片采集，发现0.375成本下仅捕获49.5%孤立肿瘤细胞病灶。

[阅读原文](https://arxiv.org/abs/2611.38045)

## 内容

arXiv:2611.38045v1 Announce Type: new
Abstract: Cost-saving whole-slide analysis encodes only part of each slide at high magnification and is judged by slide-level accuracy. We measured what it loses on lymph node slides with isolated tumour cells (ITC). On 492 CAMELYON17 slides from five centres, in leave-one-centre-out folds over constructed cases, we audited a learned acquisition policy (SASHA, adapted to foundation-model features, three seeds) against scout and random comparators matched per slide in encoder passes, with attention over all tiles as reference. The endpoint was capture of 976 annotated lesions. At 0.375 of full cost, SASHA captured 0.495 (95% CI 0.336-0.677) of lesions on 29 ITC slides, against 0.884 for attention. Against its own full-slide classifier, SASHA's area under the ROC curve (AUROC) fell from 0.931 to 0.867 overall but from 0.753 to 0.563 for ITC versus negative slides (ITC AUROC), exceeding the pooled loss by 0.126 (post hoc; 95% CI 0.019-0.237); the direction held in every seed. Under one frozen classifier at the same cost, ITC AUROC fell by 0.08-0.17 for SASHA's tiles and both random comparators, while pooled AUROC fell by 0.02-0.06; a lesion-supervised scout policy's ITC loss was not established. A calibrated fallback rule on SASHA's score released 16/98 small-lesion slides as negative in development. A lesion-supervised scout gatekeeper met three frozen criteria once on 858 held-out same-family slides (1/130 small-lesion slides released; 0.836 of full cost; specificity change -0.014), saving mainly through early stops on macrometastases. Evaluations of cost-saving acquisition should report lesion capture by metastasis category at matched total cost.
