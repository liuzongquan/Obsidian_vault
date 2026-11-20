---
title: "DatalogBench: Evaluating Large Language Models on Text-to-Datalog Synthesis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.37233"
tags: ["DatalogBench", "text-to-Datalog", "递归推理"]
---

# DatalogBench: Evaluating Large Language Models on Text-to-Datalog Synthesis

构建136项文本到Datalog合成基准，六模型精确匹配最高75.7%，编码Agent达86.8%。

[阅读原文](https://arxiv.org/abs/2609.37233)

## 内容

arXiv:2609.37233v2 Announce Type: replace-cross
Abstract: Datalog underpins reasoning tasks such as program analysis, but its programs are hard to write. Existing synthesizers automate this task but require users to state their intent as input-output examples. Large language models (LLMs) suggest a more natural route, text-to-Datalog synthesis from a natural-language question, yet how well they do so has not been systematically evaluated. We present DatalogBench, a benchmark of 136 text-to-Datalog synthesis tasks curated from existing Datalog-based artifacts. Synthesized programs are graded by execution on held-out inputs against an oracle validated by mutation analysis. Across six LLMs and four prompting configurations, exact match peaks at 75.7%; an input-output example raises it by about six points, while relation descriptions add little. Under direct prompting, most failures occur at compile time, typically because a model invents auxiliary predicates that it never declares or types consistently. Two coding agents reach up to 86.8% and eliminate nearly all such failures, leaving mostly semantic errors concentrated in recursive tasks. DatalogBench thus identifies recursive reasoning and decomposition as open challenges for current LLMs and agents, and offers a reliable, execution-grounded measure of both.
