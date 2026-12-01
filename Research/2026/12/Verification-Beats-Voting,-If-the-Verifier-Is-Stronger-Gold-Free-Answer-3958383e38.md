---
title: "Verification Beats Voting, If the Verifier Is Stronger: Gold-Free Answer Selection Without Re-Solving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38395"
tags: ["ESV", "答案选择", "自一致性"]
---

# Verification Beats Voting, If the Verifier Is Stronger: Gold-Free Answer Selection Without Re-Solving

提出无金标ESV验证策略，在GSM8K/MATH-500/JEEBench上比CoT maj@4提升3.5-5.9点。

[阅读原文](https://arxiv.org/abs/2611.38395)

## 内容

arXiv:2611.38395v1 Announce Type: new
Abstract: Self-consistency returns the majority answer over several chains of thought, selecting by frequency alone, so it cannot see whether the reasoning behind a candidate is valid. For small open-weight models the best answer already present among four samples beats their majority vote by 6 points on GSM8K, 12 on MATH-500 and 18 on JEEBench. We introduce ESV (Explicit Strategy Verification), a gold-free procedure that closes part of that gap without re-solving: a zero-cost disagreement gate, one contrastive verification call binding each candidate's strategy to quoted givens and discharging its preconditions, and a deterministic rule accepting only candidates with no mismatched binding and no violated condition. Across 2,918 instances ESV improves on CoT maj@4 by 5.0, 5.9 and 3.5 points (148 repairs against 4 regressions, p <= 10^-7 each), and by 3.8, 6.7 and 2.8 points on the untouched originals alone, which no checker helped select. Universal Self-Consistency reaches significance on none. Two experiments then locate that gain, and the second is a negative result we report in full. The checker's identity decides the sign of the effect: under the identical prompt, candidates and rule, the solver checking its own samples instead loses 3.3, 2.3 and 2.2 points, and a likelihood-ratio criterion fixed on development data predicts both outcomes in advance. But the structured form is not what pays. Free-form adjudication by the same checker beats ESV by 0.6, 3.7 and 9.2 points, a shortfall we trace to the checker's verdict rather than to our rule; what the form adds is an interpretable failure label, on GSM8K only. Every problem is paired with a structural perturbation that breaks or preserves the strategy the original invites, manufacturing selection errors of known cause.
