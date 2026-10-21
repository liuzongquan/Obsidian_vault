---
title: "Composable Parametric Demographic Injection for Values Survey Simulation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23867"
tags: ["PARADE", "价值观调查", "LoRA组合"]
---

# Composable Parametric Demographic Injection for Values Survey Simulation

论文提出 PARADE，用可组合的属性级人口统计 LoRA 模块模拟问卷受访者，在世界价值观调查与 SocioBench 上将 KL 散度最多降低 52.8%。

[阅读原文](https://arxiv.org/abs/2610.23867)

## 内容

arXiv:2610.23867v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used as simulated respondents in computational social science, yet accurately reproducing population-specific heterogeneous response distributions remains challenging. Existing methods such as demographic prompting are sensitive to prompt design and increase inference overhead, while parameter-based methods struggle to reuse demographic information efficiently, limiting generalization to unseen combinations. In this regard, we propose PARADE, a composable PARAmetric DEmographic injection framework that represents each demographic attribute value with a reusable and composable LoRA module. Specifically, PARADE separates task-common survey capability from demographic-specific value shifts via a shared Task LoRA and attribute-level Demographic LoRAs, with composition calibration to reduce parameter interference. At inference time, target population models can be constructed on demand by recombining the relevant modules, including demographic combinations not observed during training. Extensive experiments on the World Values Survey and SocioBench across three backbone models show that PARADE achieves strong population-level distribution alignment while maintaining competitive predictive performance, reducing KL divergence by up to 52.8% relative to the strongest baseline.
