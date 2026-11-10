---
title: "English Calibration Erodes Lithuanian in Expert-Pruned Mixture-of-Experts Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.07654"
tags: ["专家剪枝", "MoE", "立陶宛语"]
---

# English Calibration Erodes Lithuanian in Expert-Pruned Mixture-of-Experts Language Models

用REAP剪枝四个MoE模型发现英语校准不能迁移到立陶宛语，25%剪枝下英语理解中位降1.7点而立陶宛语降21.4点。

[阅读原文](https://arxiv.org/abs/2611.07654)

## 内容

arXiv:2611.07654v2 Announce Type: replace
Abstract: Expert pruning compresses Mixture-of-Experts (MoE) language models by removing the experts that a calibration set marks as unimportant. Studies of high-resource languages largely find that English calibration transfers well to other languages. We test this for Lithuanian: we pruned four MoE models with REAP, removing 25% or 50% of the experts with English, Lithuanian or mixed calibration, and evaluated both languages on reading comprehension, translation and language modelling. English calibration does not transfer to Lithuanian: at 25% pruning, English comprehension fell by a median of 1.7 points but Lithuanian by 21.4. The transfer is asymmetric. Lithuanian calibration removed most of the Lithuanian loss and never significantly hurt English comprehension, which was on average 2.5 points better than under English calibration; only English language modeling got slightly worse. Routing suggests why: in the last layers, Lithuanian sends 55-72% of its expert selections to just eight experts, against 19-39% for English, and English calibration removes some of these experts. Compressed models should be calibrated, and evaluated, in every language they must serve.
