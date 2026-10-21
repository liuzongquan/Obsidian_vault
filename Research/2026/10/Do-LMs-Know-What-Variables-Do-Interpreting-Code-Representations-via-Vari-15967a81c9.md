---
title: "Do LMs Know What Variables Do? Interpreting Code Representations via Variable Roles"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24118"
tags: ["变量角色", "稀疏自编码器", "代码表示"]
---

# Do LMs Know What Variables Do? Interpreting Code Representations via Variable Roles

论文用 Sajaniemi 变量角色分类法构建 12.7 万代码文件语料，考察 LLM 与 SAE 对累加、遍历等角色的可恢复性与可控性。

[阅读原文](https://arxiv.org/abs/2610.24118)

## 内容

arXiv:2610.24118v1 Announce Type: new
Abstract: Variable roles describe recurring behaviors such as accumulation, traversal, and retaining the best candidate encountered. We use Sajaniemi's independently defined taxonomy to study which role distinctions can be recovered from large language models, how sparse autoencoders (SAEs) retain those distinctions, and whether associated directions support control of generation. We introduce static annotation rules for all eleven roles and a corpus of 126,926 natural-code files across five languages. Across five model-SAE systems, residual probes outperform individual SAE features and tested lexical baselines, with modest losses after neutral target renaming. Combining SAE features closes much of the single-feature gap, but probes on SAE reconstructions are less sensitive to role-changing edits reviewed by LLMs. High paired ranking accuracy coexists with frequent false positives at fixed thresholds. During generation, interventions often change role annotations at the cost of correctness; changes accompanied by passing tests show no clear aggregate advantage over random controls. The benchmark separates role-related recoverability, SAE fidelity, and correctness-preserving control through matched prediction, source edits, and generation interventions.
