---
title: "Patient Register Does Not Alter Clinical AI Diagnosis: A 115,200-Call Paired Equivalence Study"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39634"
tags: ["临床AI诊断", "115200次调用", "语义相似度"]
---

# Patient Register Does Not Alter Clinical AI Diagnosis: A 115,200-Call Paired Equivalence Study

研究将400例病例改写为六种语域，8模型共11.5万次调用，诊断准确率波动小于3个百分点，语义相似度落在等价区间内。

[阅读原文](https://arxiv.org/abs/2611.39634)

## 内容

arXiv:2611.39634v1 Announce Type: new
Abstract: Background: Patients' communication style may change the clinical advice produced by AI agents, but that evidence comes from conversational interaction in a single language. Whether it generalises to the commoner paradigm, where a complete record is submitted once and a diagnosis returned, is unknown. Methods: We rewrote 400 real outpatient and emergency cases into six clinically equivalent registers (baseline, polite, low education, anxious, dialectal, health literate), locking clinical content with structured fact anchors (100% agreement across 4,800 paired cases), in Chinese and English. Eight models completed 115,200 calls at temperature 0, three repetitions per cell. Co-primary endpoints were diagnostic accuracy and output semantic similarity, analysed under a prespecified equivalence margin of +/-0.05. Results: Accuracy range across registers was below 3 percentage points for all five frontier models (91.3-99.1%), with no monotonic trend. Against a run-to-run noise baseline of 0.6398, similarity differences were -0.0147 (polite), -0.0066 (low education), -0.0161 (anxious), -0.0132 (dialectal) and -0.0038 (health literate), all 95% CIs inside +/-0.05. Case-by-case review found no substantive difference in any case; the primary diagnosis text changed in 22 (5.5%), all differences of detail. By contrast, keyword-based anchor retention on the same data shows a 6.85 percentage point loss (95% CI 6.18 to 7.50; p < 0.0001), because models restate patients' words rather than the canonical anchor terms: lexical matching fails while meaning is unchanged. Conclusions: Under single submission of a complete record, patient register does not alter the diagnosis or output content of frontier clinical AI. Reported register effects may be specific to conversational interaction, assessment should use semantic rather than lexical fidelity metrics.
