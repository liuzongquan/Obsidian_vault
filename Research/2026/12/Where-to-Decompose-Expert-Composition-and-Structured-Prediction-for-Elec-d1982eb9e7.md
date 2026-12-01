---
title: "Where to Decompose: Expert Composition and Structured Prediction for Electrodiagnostic Interpretation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39223"
tags: ["肌电诊断", "专家组合", "结构化预测"]
---

# Where to Decompose: Expert Composition and Structured Prediction for Electrodiagnostic Interpretation

在Qwen3-8B上增补4个疾病专家并校验断言，诊断槽F1由0.848升至0.883，并提升报告诊断一致性。

[阅读原文](https://arxiv.org/abs/2611.39223)

## 内容

arXiv:2611.39223v1 Announce Type: new
Abstract: Disease-specific specialization may improve medical interpretation, but simply combining specialized models does not necessarily improve a strong domain-adapted model. We study when specialization helps on a cohort of 15,247 real electrodiagnostic (EDX) studies. We augment a domain-adapted Qwen3-8B backbone with 4 selected disease-specific experts, whose claims are checked against the study measurements before combination. This improves diagnosis-slot F1 from 0.848 for the backbone alone to 0.883 (+0.034, 95% CI [+0.021, +0.049]). Under reference-only F1, which counts every prediction absent from the physician report as an error, the gain is +0.003 (95% CI [-0.013, +0.020]) and not significant. Ablations show why each design choice matters. Replacing the backbone with all 6 trained experts reduces F1 to 0.808, and adding unchecked expert claims to the backbone gives 0.855, no significant gain over the backbone alone. Backbone preservation contributes +0.049 F1 along the ablation path, and claim checking contributes +0.028 when the backbone is kept. Frontier LLMs do not provide a better fusion mechanism: given both the backbone prediction and expert claims, GPT-5.6 and Sonnet-4.6 reach only 0.805 and 0.807, respectively. We further use the predicted diagnostic slots as an explicit intermediate state for report generation. Providing these slots improves diagnosis preservation, the agreement of report diagnoses with the physician reference, from 0.749 to 0.799 for GPT-5.6 and from 0.604 to 0.758 for Sonnet-4.6. These results support selective expert augmentation of a domain-adapted backbone and structured diagnosis before report generation.
