---
title: "An agentic system for automated evidence-grounded echocardiography interpretation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35311"
tags: ["EchoKepler", "超声心动图", "医疗Agent"]
---

# An agentic system for automated evidence-grounded echocardiography interpretation

论文提出EchoKepler超声心动图Agent，按获取视图预测、多轮工具调用、自我反思与报告生成四步，24项检测任务平均AUROC比EchoCLIP高9.6%。

[阅读原文](https://arxiv.org/abs/2611.35311)

## 内容

arXiv:2611.35311v1 Announce Type: new
Abstract: Echocardiography is performed millions of times each year to monitor valvular disease, heart failure and ventricular function. Its interpretation is a demanding multi-step process requiring years of expertise and practice. The analysis is fundamentally challenging because each study comprises over a hundred videos acquired from multiple standardized views. Clinicians must gather decisive evidence across acquisition views, assess structural and functional abnormalities, and decide the next examination before making a diagnosis. Yet existing foundation models rely on single-step predictions, falling short of this iterative, multi-step reasoning.
Here, we introduce EchoKepler, an agentic system for automated, evidence-grounded echocardiography interpretation. Inspired by how cardiologists read echos, EchoKepler orchestrates four core steps: acquisition view prediction, multi-turn tool invocation, self-reflection, and report generation. EchoKepler selectively invokes a suite of 24 diagnostic tools, customizing tool choice and execution order on a per-patient basis. We evaluate EchoKepler extensively on held-out cohorts from UW Medicine. Its diagnostic tools outperform the strongest foundation model, EchoCLIP, by 9.6% in average AUROC across 24 detection tasks. For clinical decision-making, EchoKepler predicts surgical indications from echocardiograms alone with an AUROC of 0.958. As an agentic reporting system, it substantially outperforms strong general-purpose and medical-specific models including GPT-5.4 and MedGemma v1.5. Patient-specific selective tool invocation also decisively surpasses executing all available tools. Finally, enabled by its self-reflective design, EchoKepler examines interval changes across serial studies, enabling longitudinal analysis of disease progression. EchoKepler thus delivers accurate, evidence-grounded, and traceable interpretations of echocardiograms.
