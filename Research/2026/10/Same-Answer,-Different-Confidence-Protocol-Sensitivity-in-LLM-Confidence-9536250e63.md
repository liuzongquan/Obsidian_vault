---
title: "Same Answer, Different Confidence: Protocol Sensitivity in LLM Confidence Calibration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.27752"
tags: ["置信度校准", "测量协议", "ECE"]
---

# Same Answer, Different Confidence: Protocol Sensitivity in LLM Confidence Calibration

发现LLM口头置信度与token置信度的比较结果随测量协议变化，20种设置中19种位移区间排除零。

[阅读原文](https://arxiv.org/abs/2605.27752)

## 内容

arXiv:2605.27752v4 Announce Type: replace
Abstract: Large language models (LLM) can state their confidence in an answer (verbalized confidence), or the confidence can be read from the probability of the answer's tokens (token confidence). Comparisons of the two ask which is better calibrated, but the token probability of an answer depends on the text that precedes it. Across five open LLMs and four question-answering datasets, we fix each answer, its verbalized confidence, and its correctness label, and vary how each score is measured. The scores themselves change with the protocol, and so does the comparison between them. Changing the context in which the token probability is read shifts the gap between the two scores by about the size of the gap itself (.287 vs. .304 in expected calibration error, ECE; .189 vs. .145 in AUROC). The 95% interval of the shift excludes zero in 19 and 17 of the 20 settings, and under AUROC the shift has the same sign in all of them, so the context changes how answers are ranked. The better score flips in 8 settings under each metric, counting only flips that the intervals support, and the shift also appears in four larger models of up to 72B parameters. Most of the shift appears with changes to the instruction, not to the position of the answer. Other measurement choices also matter, and stated confidence depends on how a supplied answer is written. We turn these results into a reporting checklist for LLM confidence and its comparisons.
