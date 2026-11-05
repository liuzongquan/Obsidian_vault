---
title: "Overview of the NTCIR-19 SciClaimEval Task: Cross-modal Claim Verification in Scientific Papers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06090"
tags: ["SciClaimEval", "科学声明验证", "多模态证据"]
---

# Overview of the NTCIR-19 SciClaimEval Task: Cross-modal Claim Verification in Scientific Papers

发布科学论文图表声明验证任务，最佳系统配对准确率98.1%，但单证据验证仍困难。

[阅读原文](https://arxiv.org/abs/2611.06090)

## 内容

arXiv:2611.06090v1 Announce Type: new
Abstract: This paper presents an overview of \emph{SciClaimEval}, a pilot task at NTCIR-19 on verifying scientific claims against the tables and figures of the papers in which they appear. Our dataset pairs authentic claims from 180 papers in machine learning, natural language processing, and medicine with contrastive versions of their tables and figures, one supporting the claim and one minimally modified so that it does not. The task comprises two subtasks: deciding whether a piece of evidence supports a claim, and selecting which of two evidence versions does. Twenty-two teams registered, the highest number among NTCIR-19 tasks, and 14 submitted 177 runs. Most systems built on multimodal large language models, relying on prompting and multi-stage inference rather than task-specific fine-tuning. On the first subtask, the best systems reached 98.1\% pair accuracy, but all six top-ranked systems relied on the contrastive pairs; the best system that judged each claim-evidence pair on its own scored 24.3 points lower. Open-weight models, embedded in carefully designed pipelines, matched proprietary ones. Yet verifying a single claim against its evidence, the setting that matters in practice, remains an open problem.
