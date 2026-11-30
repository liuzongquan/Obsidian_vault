---
title: "Multi-agent LLM consultation increases agreement but weakens it as a deferral signal in medical question answering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35773"
tags: ["多智能体会诊", "投票一致性", "MedQA"]
---

# Multi-agent LLM consultation increases agreement but weakens it as a deferral signal in medical question answering

论文发现九次调用多智能体会诊提高一致率，但使投票一致性检测错误答案的AUROC从62-69降至54-57，建议用会诊前投票一致性决定是否转交医生。

[阅读原文](https://arxiv.org/abs/2611.35773)

## 内容

arXiv:2611.35773v1 Announce Type: new
Abstract: In medical question answering, agreement among independently sampled answers can help determine when to defer to a clinician. Multi-agent consultation lets agents revise their answers after reading a report synthesised from their initial analyses, so the same report can influence multiple votes. We tested how consultation changes the ability of vote agreement to identify incorrect answers. For each of three open-weight models, we ran a nine-call consultation protocol on MedQA-USMLE and a 2,000-question subset of VM14K, a Vietnamese medical question-answering benchmark. We recorded every vote before and after consultation. Consultation increased unanimity in every model-benchmark setting and reduced the AUROC of vote agreement for detecting incorrect answers from 62-69 to 54-57, near the chance level of 50. Dissenting agents tended to adopt the initial majority answer even when it was incorrect, and a simulation showed that this alone is enough to explain the loss. On MedQA-USMLE, among answers that were unanimous after consultation, accuracy was 81-94% when the initial votes were unanimous and 58-63% when the initial votes were split 2-1. In additional experiments on the VM14K subset, the decline in AUROC persisted in a council of three different models and in a variant in which agents read one another's full analyses. These results support using agreement among pre-consultation votes to guide deferral.
