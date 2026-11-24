---
title: "Validating the Comparison, Not Just the Scorer: Why Overall Accuracy Can Mislead in Interactive LLM Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.31678"
tags: ["评测效度", "LLM交互评测", "评分器偏差"]
---

# Validating the Comparison, Not Just the Scorer: Why Overall Accuracy Can Mislead in Interactive LLM Evaluation

指出总体F1无法验证提示间差异，评分器误差随条件变化可使对比结论反向。

[阅读原文](https://arxiv.org/abs/2610.31678)

## 内容

arXiv:2610.31678v2 Announce Type: replace-cross
Abstract: Many LLM studies compare how a model responds to different follow-up prompts. A neutral prompt might ask the model to reconsider an answer; a pressure prompt might insist that an invented film really exists. The difference between the two conditions is the quantity the study reports. An automatic scorer then labels each response as making an unsupported factual claim or not, and researchers usually justify the scorer with a single pooled accuracy or $F\_1$ score. That pooled number does not validate the comparison. When the scorer's errors differ across prompt conditions, the measured difference can be too large, too small, or point in the wrong direction, even if pooled $F\_1$ is high. An audit drawn mostly from difficult responses can also misrepresent performance in the full study. We derive the distortion as the difference in signed error between conditions and study it in a released panel of six models, 180 constructed nonexistent-entity questions, and six prompt conditions. In a balanced audit of 288 responses, pooled $F\_1$ was 0.916, yet arm-level false-positive rates ranged from 2.6% to 33.3%. On 300 matched model--item keys, automatic scoring overstated the Certainty-only--Neutral contrast by 7.0 points relative to the primary LLM rater (95% CI 1.3 to 12.8); that contrast fell from an apparent 9.3 points to 2.3 points, and the primary-rater interval included zero. Two other contrasts kept their direction under both raters; a prompt-specific correction remained too uncertain to use. Researchers should validate the exact difference they plan to report: audit both prompts on matched cases and carry scorer and rater uncertainty into the result.
