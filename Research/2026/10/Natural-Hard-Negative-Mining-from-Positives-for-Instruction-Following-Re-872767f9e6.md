---
title: "Natural Hard-Negative Mining from Positives for Instruction-Following Retrieval"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36900"
tags: ["NHNM", "指令检索", "难负样本"]
---

# Natural Hard-Negative Mining from Positives for Instruction-Following Retrieval

提出从正例中挖掘自然难负样本的方法，用近7000条训练样本使中小模型在指令跟随检索上竞争力提升。

[阅读原文](https://arxiv.org/abs/2610.36900)

## 内容

arXiv:2610.36900v1 Announce Type: new
Abstract: Instruction-following information retrieval (IFIR) requires retrievers to rank documents by both a query and its instance-specific instructions, yet instruction-conditioned contrastive supervision remains scarce. Existing synthetic methods typically fix a positive passage and generate additional negatives, overlooking the hard-negative potential of the original positive. We propose Natural Hard-Negative Mining (NHNM), which promotes convertible negatives under query-compatible instructions and repurposes original positives as natural instruction hard negatives. Its automated Candidate Cleaning, Reversal Construction, and Geometry Filtering pipeline produces compact, high-contrast supervision aligned with the pretrained retrieval space. Applied to MSMARCO, NHNM yields NHNM-MARCO, an IFIR training set of nearly 7K instances. On InstructIR and FollowIR, models with 568M to 4B parameters fine-tuned on NHNM-MARCO achieve strong instruction-following performance and match or surpass substantially larger retrievers in several settings. Controlled analyses and ablations attribute these gains to natural hard-negative supervision rather than model scale or training-data volume.
