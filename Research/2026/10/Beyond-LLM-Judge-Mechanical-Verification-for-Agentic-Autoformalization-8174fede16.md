---
title: "Beyond LLM Judge: Mechanical Verification for Agentic Autoformalization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20573"
tags: ["Lean形式化", "FLMF", "自动形式化"]
---

# Beyond LLM Judge: Mechanical Verification for Agentic Autoformalization

结合LLM语义评审与机械数值、空泛性检查验证Lean形式化，构建DLMF函数库并在三个标注集上错误接受率最低。

[阅读原文](https://arxiv.org/abs/2610.20573)

## 内容

arXiv:2610.20573v2 Announce Type: replace-cross
Abstract: We introduce a novel method for verifying Lean formalizations that goes beyond LLM-judged faithfulness. Unlike most verification methods, which rely on LLMs or trained models, our method combines LLM-based semantic review with mechanical numerical and vacuity checks, providing checkable feedback and detecting errors missed by LLM judges. We apply this method, along with our Extract-Verify-Proof autoformalization pipeline, to construct the Formalized Library of Mathematical Functions (FLMF), a partial formalization of the NIST Digital Library of Mathematical Functions (DLMF). On three labeled datasets, our method achieves the lowest accepted-error rate among the evaluated methods, measured as the fraction of incorrect statements accepted by the verification method. Expert review of the results also identifies translation and source defects in existing datasets. Code available at https://github.com/annamei1/FLMF-Ch7ErrFunc-Release.git.
