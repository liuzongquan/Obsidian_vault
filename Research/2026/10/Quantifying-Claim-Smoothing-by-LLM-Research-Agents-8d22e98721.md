---
title: "Quantifying Claim Smoothing by LLM Research Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35793"
tags: ["SmoothScore", "研究报告", "断言平滑"]
---

# Quantifying Claim Smoothing by LLM Research Agents

指出LLM研究Agent会把冲突来源抹平成过度自信的结论，提出claim级评分管线SmoothScore量化，7个系统4个数据集上普遍存在断言平滑。

[阅读原文](https://arxiv.org/abs/2610.35793)

## 内容

arXiv:2610.35793v1 Announce Type: new
Abstract: Deep research, or any use of large language models (LLMs) to read a large document collection and produce insights, requires synthesizing information from different sources. In this work, we find that LLMs produce long-form research reports that read as confident syntheses but which fail to accurately reflect the underlying documents. We call this failure smoothing. In collapsing diverse and potentially conflicting sources into a single narrative, the model discards the evidential "jaggedness" of its corpus and asserts conclusions more decisive than the citations can support. We introduce a claim level scoring pipeline, SmoothScore, to quantify this effect. Our pipeline extracts key conclusive claims from model generated reports, then finds evidence relevant to each claim and clusters that evidence along high level aspects. Finally, each claim is scored with respect to the evidence to quantify the degree of smoothing done by the agent. Across 7 systems and 4 datasets, we find that agents consistently produce stronger claims than warranted.
