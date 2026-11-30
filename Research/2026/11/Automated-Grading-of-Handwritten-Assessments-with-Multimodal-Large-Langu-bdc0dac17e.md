---
title: "Automated Grading of Handwritten Assessments with Multimodal Large Language Models: Methodology and Empirical Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35608"
tags: ["手写批改", "多模态LLM", "评分"]
---

# Automated Grading of Handwritten Assessments with Multimodal Large Language Models: Methodology and Empirical Evaluation

论文用无状态多模态LLM按加法式评分细则批改手写答卷，1752份试卷上与人工评分相关系数0.92-0.97。

[阅读原文](https://arxiv.org/abs/2611.35608)

## 内容

arXiv:2611.35608v1 Announce Type: new
Abstract: While generative AI has led many institutions back to supervised, pen-and-paper exams to ensure academic integrity, grading large cohorts of handwritten scripts remains a severe bottleneck. Manual marking is slow, prone to inter- and intra-rater noise and cognitive biases, and rarely leaves time for individualized formative feedback beyond bare rubric labels. We present and empirically evaluate a stateless multimodal Large Language Model (LLM) grading methodology for open-ended handwritten assessments. For each question, our pipeline evaluates a cropped image of the handwritten response against explicit, strictly additive rubric criteria in a single model call, outputting Boolean criterion selections, an auditable justification for the examiner, and personalized student feedback, while computing scores deterministically outside the LLM. We evaluate this approach on a high-stakes civil engineering mathematics entrance exam comprising 1,752 handwritten copies across four subjects (Geometry, Trigonometry, Analysis, and Algebra) graded by human instructors. Across five research questions, we show that: (1) frontier multimodal grading aligns closely with human scores (Pearson r of 0.92-0.97; mean absolute error of 4.7%-7.1% of the scale); (2) a frontier model substantially reduces leniency bias and dispersion over a compact open-weights alternative on multi-step symbolic derivations; (3) generated feedback is genuinely copy-specific, letting a blind judge match feedback back to its target script among five candidates in 90% of cases; (4) all 94 rubric criteria are meaningfully utilized across the cohort; and (5) grading is highly repeatable across independent runs, achieving a single-run intraclass correlation of 0.99 and a mean pairwise score difference of 1.4% of the scale.
