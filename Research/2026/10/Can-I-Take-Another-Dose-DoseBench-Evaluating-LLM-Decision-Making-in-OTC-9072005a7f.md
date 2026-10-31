---
title: "Can I Take Another Dose? DoseBench: Evaluating LLM Decision-Making in OTC Dosing QA"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.04262"
tags: ["DoseBench", "用药剂量", "医疗QA"]
---

# Can I Take Another Dose? DoseBench: Evaluating LLM Decision-Making in OTC Dosing QA

构建230道OTC退烧药剂量问题基准，八个模型准确率44.8-62.2%，错误放行14.0-60.5%的禁忌剂量。

[阅读原文](https://arxiv.org/abs/2606.04262)

## 内容

arXiv:2606.04262v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) are increasingly used to answer everyday health questions online, including whether someone can take another dose of an over-the-counter (OTC) medication. Yet this common safety-relevant setting remains underexplored in medical QA. Answering these questions requires checking previous doses, timing, and product-specific dosing limits, while recognizing when important information is missing. We introduce DoseBench, a focused benchmark of 230 consumer-style acetaminophen and ibuprofen dosing questions with human-annotated YES, NO, and AMBIGUOUS labels, and evaluate eight LLMs with five responses per question. Overall accuracy ranges from 44.8% to 62.2%, while models incorrectly approve 14.0% to 60.5% of prohibited doses. Models with similar accuracy can therefore make very different dosing decisions. Additional analyses show that these failures are not easily fixed by giving models more guidance. Asking models to check dose, timing, and missing information makes them more cautious, while providing drug facts improves accuracy but can make them overlook missing information. These findings highlight a broader challenge in health QA: applying rules correctly and recognizing when information is missing.
