---
title: "Uncertainty Is Not a Safety Net for Clinical VQA, but Can It Anticipate Model Failure?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.16583"
tags: ["不确定性估计", "临床VQA", "NOTA扰动"]
---

# Uncertainty Is Not a Safety Net for Clinical VQA, but Can It Anticipate Model Failure?

评测8种不确定性方法在12个临床VQA模型上的表现，发现其质量随模型准确率同步下降。

[阅读原文](https://arxiv.org/abs/2606.16583)

## 内容

arXiv:2606.16583v3 Announce Type: replace
Abstract: Safe deployment of clinical vision-language models (VLMs) requires reliable uncertainty estimation (UE): a signal indicating when predictions should be trusted or escalated to a clinician. We test whether current UE methods actually deliver this signal. Benchmarking 8 methods across 12 VLMs on clinical visual question-answering (VQA), we find that UE quality is not an intrinsic property of the UE method: it tracks model accuracy, degrading precisely where the model performance is weakest, and therefore where reliability is most needed. When we stress-test models by hiding the correct option among the multiple-choice answers (NOTA perturbations), accuracy collapses while uncertainty barely changes, leaving models systematically miscalibrated. Yet, we find that uncertainty on the unperturbed input reliably anticipates which predictions will collapse under NOTA, indicating that UE in current VLMs carries diagnostic information about model fragility. Our results position UE as a diagnostic tool for identifying fragile predictions and motivate perturbation-based evaluation as a path toward safe clinical deployment.
