---
title: "RLVR Makes Old Answers More Common on MATH-Perturb but Not on New Problems"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03956"
tags: ["RLVR", "MATH-Perturb", "旧答案偏差"]
---

# RLVR Makes Old Answers More Common on MATH-Perturb but Not on New Problems

论文对比六组基座与RLVR模型，发现RLVR使MATH-Perturb上被修改题目的旧答案出现比例升至1.21倍，而新写题目上为0.68。

[阅读原文](https://arxiv.org/abs/2612.03956)

## 内容

arXiv:2612.03956v1 Announce Type: cross
Abstract: Reinforcement learning with verifiable rewards (RLVR) improves the mathematical reasoning of language models, but may not remove all errors equally. This paper studies one error: giving the answer of a well-known original problem (the old answer) after a modification has changed the correct answer. On MATH-Perturb, which has two modified versions of each of 279 hard MATH problems, we compare six public pairs of a base model and an RLVR model trained from it. The RLVR ratio of an answer is the number of times the RLVR model gives the answer divided by the number of times the base model gives it. On MATH-Perturb, the old answer has an RLVR ratio of 1.21 (95% CI 1.07-1.35). The RLVR ratio of the most common other wrong answer is 0.84. The RLVR ratio of the answer to the other modified version, which no model can have seen in pretraining, is 0.98. Our own RLVR training of Qwen2.5-1.5B reproduces the rise of the old answer, also without training problems that resemble MATH-Perturb problems; training with a random reward does not. On 260 newly written problems, the old answer has an RLVR ratio of 0.68, compared with 1.21 on MATH-Perturb. Because the new problems also differ from MATH in source and style, the cause of this difference is not identified. Tests of RLVR on modified problems should therefore compare the old answer with other wrong answers and include newly written problems. We release the 260 problems and the programs that compute their answers.
