---
title: "OpCredit: Operation-Aware Policy Learning for Agentic Knowledge Graph Question Answering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21345"
tags: ["OpCredit", "知识图谱问答", "策略学习"]
---

# OpCredit: Operation-Aware Policy Learning for Agentic Knowledge Graph Question Answering

提出操作感知策略学习框架OpCredit，结合分支结果信用与前沿转移信用，在三个KGQA基准上取得一致提升。

[阅读原文](https://arxiv.org/abs/2610.21345)

## 内容

arXiv:2610.21345v1 Announce Type: new
Abstract: Agentic knowledge graph question answering(KGQA) relies on sequences of executable operations, but trajectory-level rewards obscure their individual contributions. Successful trajectories may contain ineffective operations, while failed trajectories may contain useful ones. To assess individual operations, we propose OpCredit, an operationaware policy-learning framework that combines downstream outcome credit with immediate transition credit: Branch Outcome Credit (BOC) reuses ordinary rollouts to compare terminal task rewards observed after different operations under matched navigation contexts; Frontier Transition Credit (FTC) measures operation-induced changes in answer-conditioned frontier potential. The two complementary signals jointly supervise the corresponding decision spans during training, while inference uses only the learned policy and standard KG interface. Experiments on ComplexWebQuestions, WebQSP, and GrailQA across three backbones demonstrate consistent improvements in KGQA performance.
