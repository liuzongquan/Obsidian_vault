---
title: "From Copying to Composition: How Language Models Develop In-Context Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19113"
tags: ["上下文学习", "Copying到Composition", "训练动态"]
---

# From Copying to Composition: How Language Models Develop In-Context Learning

用受控诊断分离复制与组合式ICL，在17个模型中发现约三分之一偏好复制答案，检查点分析显示模型远早于准确率提升就开始优先关注任务相关token。

[阅读原文](https://arxiv.org/abs/2610.19113)

## 内容

arXiv:2610.19113v1 Announce Type: new
Abstract: In-context learning (ICL) allows language models to adapt their behavior from instructions and demonstrations in a prompt, but accuracy alone does not reveal how contextual information controls their predictions. We study the acquisition and trainability of ICL with a controlled diagnostic that separates copying a nearby demonstration from integrating information across the prompt. Across 17 models, about a third prefer the copied answer, a few are undecided, and the rest prefer the rule-consistent answer, which goes with higher accuracy and with control by the requested value rather than the closest conflicting example. Checkpoint analyses show that models begin prioritizing task-relevant prompt tokens over conflicting examples long before their accuracy improves beyond chance level. In matched training experiments, synthetic documents that define endings and then query them shift models toward compositional responses on the controlled diagnostic, whereas fine-tuning on definition exercises built from rewritten real documents improves accuracy when prompts reassign label meanings. The results suggest that ICL is not acquired as a single, uniform capability. Instead, prompt control, answer preference, construction without candidates, and transfer can develop along distinct trajectories.
