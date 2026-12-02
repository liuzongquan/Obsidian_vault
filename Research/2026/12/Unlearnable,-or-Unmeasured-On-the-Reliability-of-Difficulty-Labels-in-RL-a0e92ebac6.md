---
title: "Unlearnable, or Unmeasured? On the Reliability of Difficulty Labels in RLVR"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.40115"
tags: ["RLVR", "难提示", "难度标签"]
---

# Unlearnable, or Unmeasured? On the Reliability of Difficulty Labels in RLVR

复查RLVR中难提示不可学习现象，发现其仍以约三分之一速率提升，且难度标签可复现性低。

[阅读原文](https://arxiv.org/abs/2609.40115)

## 内容

arXiv:2609.40115v2 Announce Type: replace
Abstract: Reinforcement learning with verifiable rewards (RLVR) has become an important approach for improving reasoning during post-training. Recent work suggests that some difficult prompts remain resistant to learning even when they occasionally produce correct solutions. We revisit this unlearnability phenomenon and find that the affected prompts do improve, at roughly one third of the learnable rate, while the difficulty-defined set used to study them is much less reproducible than expected. These difficulty labels are estimated from a limited number of sampled responses. Combining them across seeds can further change which prompts are selected instead of simply reducing measurement noise. We develop a sampling-based framework for quantifying this instability and determining how much evaluation is required for difficulty assignments to reproduce reliably. We also revisit the gradient-similarity evidence proposed to explain unlearnability and show that part of the observed separation arises because difficult prompts provide fewer correct rollouts from which their gradients can be estimated. Matching this sample count weakens the gradient difference but does not remove it. Overall, the slow-learning phenomenon survives our reanalysis, while both the prompts used to define it and the evidence used to explain it require more careful measurement.
