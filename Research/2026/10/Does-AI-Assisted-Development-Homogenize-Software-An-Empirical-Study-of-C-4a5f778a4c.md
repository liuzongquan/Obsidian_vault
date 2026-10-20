---
title: "Does AI-Assisted Development Homogenize Software? An Empirical Study of Code Similarity, Quality, and Evolution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24093"
tags: ["代码相似度", "AI辅助开发", "实证研究"]
---

# Does AI-Assisted Development Homogenize Software? An Empirical Study of Code Similarity, Quality, and Evolution

对50个开源项目三阶段实证研究，未发现LLM或智能体辅助开发导致代码同质化或质量下降。

[阅读原文](https://arxiv.org/abs/2610.24093)

## 内容

arXiv:2610.24093v1 Announce Type: cross
Abstract: AI-assisted software development is evolving from interactive LLM assistance toward agentic systems that autonomously perform software engineering tasks, yet the effects of this shift remain insufficiently understood. We present an empirical study of 50 long-lived Java and Python open-source projects across three eras: pre-LLM, potentially LLM-assisted, and detected agentic development. Using snapshots from Software Heritage, we examine code similarity, software quality, and software evolution. Similarity is measured semantically through embedding-based cosine similarity and syntactically through CodeBLEU\*. Quality is assessed with SonarQube metrics covering maintainability, complexity, reliability, and security. Evolution is characterized by annualized growth rates of LOC, functions, classes, files, and statements, and by commit activity in the three months preceding each snapshot. Results show no consistent evidence of increased similarity as semantic and syntactic similarity decreased significantly in Java for both the LLM and agentic eras relative to the pre-LLM era, while Python showed no significant differences. Software quality remained largely stable, although the agentic era showed significantly lower code-smell and SQALE index densities. Structural growth was generally lower in the agentic era, particularly for files, whereas development activity increased moderately in Java, especially in commits and added lines. These findings challenge the assumption that LLM- and agent-assisted development necessarily homogenizes code, degrades quality, or accelerates growth.
