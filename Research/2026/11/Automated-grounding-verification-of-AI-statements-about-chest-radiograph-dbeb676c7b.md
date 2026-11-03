---
title: "Automated grounding verification of AI statements about chest radiographs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.09537"
tags: ["BRACE", "胸片核验", "引用证据"]
---

# Automated grounding verification of AI statements about chest radiographs

提出BRACE用报告与引用证据自动构建核验样本，AI陈述被接受率从0.83降至0.239，与放射科医师一致性k>0.910。

[阅读原文](https://arxiv.org/abs/2604.09537)

## 内容

arXiv:2604.09537v2 Announce Type: replace-cross
Abstract: A grounding verifier checks a statement about a patient's image against the radiology report and the cited evidence. The state-of-the-art methods for testing these verifiers remove or replace the cited evidence while the patient's report stays unchanged. To our knowledge, no existing method checks both the report and the cited evidence. We present Building Report And Citation Examples (BRACE), an automated framework that builds training examples from public radiology reports and Radiopaedia articles. We compared a lexical baseline and 42 verifiers with 0.1-284B parameters on 5 different public chest radiograph datasets. At a threshold accepting 0.90 of the supported test examples, verifiers trained with BRACE accepted a mean of only 0.239 of AI-written statements contradicted by the report. Verifiers trained without contradicted examples passed the state-of-the-art tests, yet accepted most of these statements (0.830 on average). With citations retrieved from held-out Radiopaedia articles, verifiers trained with BRACE accepted 0.169 of AI-written statements with an agreeing report and an unsupporting citation. By contrast, zero-shot large language models mostly checked the report and not the citation (they accepted 0.830 of these statements). We further assessed the framework manually, with two board-certified radiologists independently labeling a sample of test reports. The framework's labels agreed with each radiologist (k > 0.910) almost as closely as the radiologists agreed with each other (k = 0.952). Moreover, instantiating the framework for food allergens in recipes, we showed that it extends beyond clinical applications. A verifier built the same way accepted 0.493 of the statements contradicted by the recipe, whereas a lexical baseline accepted 0.898. Using both the report and the cited evidence, verifiers trained with BRACE could check AI statements before clinicians read them.
