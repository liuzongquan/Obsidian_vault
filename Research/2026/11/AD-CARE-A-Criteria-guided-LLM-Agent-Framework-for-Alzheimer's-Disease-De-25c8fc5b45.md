---
title: "AD-CARE: A Criteria-guided LLM Agent Framework for Alzheimer's Disease Dementia Assessment from Heterogeneous Routine Clinical Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.25322"
tags: ["AD-CARE", "阿尔茨海默", "临床智能体"]
---

# AD-CARE: A Criteria-guided LLM Agent Framework for Alzheimer's Disease Dementia Assessment from Heterogeneous Routine Clinical Data

提出AD-CARE标准引导LLM智能体，5.9万病例四分类准确率最高85%，医生准确率升19.3%。

[阅读原文](https://arxiv.org/abs/2603.25322)

## 内容

arXiv:2603.25322v2 Announce Type: replace-cross
Abstract: Alzheimer's disease (AD) dementia assessment in routine practice requires integrating heterogeneous, often incomplete clinical evidence while distinguishing AD from normal cognition, mild cognitive impairment, and non-AD dementia. Existing multimodal models typically collapse this evidence into end-point predictions, lacking the staged, criteria-based differential reasoning that clinical assessment requires, whereas generic large language model (LLM) reasoning remains clinically underconstrained and unreliable under incomplete inputs. Here we present AD-CARE, a criteria-guided LLM agent that performs four-class differential diagnosis from heterogeneous routine clinical data. AD-CARE structures each case through a criteria-guided reasoning scaffold of evidence organization, stage-aware syndromic staging, and dementia-only etiologic arbitration, coordinating six diagnostic skills and operate on whichever modalities are present without imputation. Across 59,019 evaluable cases from five cohorts, on a four-class differential task for which unassisted neurologists and radiologists in our paired reader study achieved 50.0% accuracy, AD-CARE reached 68.3%-85.0% accuracy, ranking first in all cohorts. Gains were concentrated where differentiation is hardest: relative to the baselines, mean F1 was 7.1% higher for AD and 13.3% higher for non-AD dementia, with non-AD false-positive rates below 1% in AD-focused cohorts. AD-CARE achieved the highest accuracy in all subgroups, and its worst subgroup matched or exceeded the best subgroup of the strongest baselines. It retained a macro-F1 of 0.652 even in high-missingness cases and lifted five standalone backbone LLMs by 2.29%-10.66%. With AD-CARE support, clinician accuracy rose by 19.3% and reading time fell 1.48-fold. These results support AD-CARE for scalable, equitable clinical decision support in AD-centered dementia assessment from routine data.
