---
title: "Metrics-in-the-Loop: Complexity Feedback Reshapes Agent-Written Code"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23817"
tags: ["复杂度反馈", "编码智能体", "圈复杂度"]
---

# Metrics-in-the-Loop: Complexity Feedback Reshapes Agent-Written Code

论文提出metrics-in-the-loop，向编码智能体注入复杂度与覆盖率反馈，显著降低代码复杂度侵蚀。

[阅读原文](https://arxiv.org/abs/2611.23817)

## 内容

arXiv:2611.23817v1 Announce Type: new
Abstract: Coding agents now write whole codebases in long autonomous runs, guided mainly by whether their tests pass. Yet passing tests alone does not reveal accumulating complexity or gaps in test coverage, which then persist as agents extend their own code. We introduce metrics-in-the-loop, an inference-time intervention that gives agents in-flight feedback: cheap, automatically computed code metrics injected into the agent's context during the trajectory. After each code-changing agent turn, we insert short feedback messages naming changed functions whose cyclomatic complexity exceeds a limit (complexity feedback) or changed lines that are skipped by tests (coverage feedback), giving the agent the opportunity to refactor code or strengthen tests before continuing. We run extensive experiments and ablations comparing several interventions across three long-horizon coding benchmarks and four strong models. We find that complexity feedback significantly reduces erosion, a measure of complexity concentration of code, without affecting held-out correctness of the code. Broadly, our experiments investigate a practical form of agent "re-railing", where timely, actionable measurements redirect agents before weaknesses become the foundation they keep building on. As agents scale to codebases with millions of lines, such interventions become critical to sustaining effective development and long-term code maintainability.
