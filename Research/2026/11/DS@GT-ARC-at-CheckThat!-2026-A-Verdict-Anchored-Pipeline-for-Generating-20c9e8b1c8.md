---
title: "DS@GT ARC at CheckThat! 2026: A Verdict-Anchored Pipeline for Generating Fact-Checking Articles"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05382"
tags: ["CheckThat! 2026", "事实核查", "文章生成"]
---

# DS@GT ARC at CheckThat! 2026: A Verdict-Anchored Pipeline for Generating Fact-Checking Articles

四阶段事实核查文章生成流水线，CLEF 2026任务3均分0.428，9队中排第3。

[阅读原文](https://arxiv.org/abs/2611.05382)

## 内容

arXiv:2611.05382v1 Announce Type: new
Abstract: Misinformation spreads faster than professional fact-checkers can manually verify it and write articles explaining their verdicts. This creates a need to automate the production of fact-checking articles. This paper details work done by the DS@GT ARC team for CLEF 2026 CheckThat! Lab Task 3 Fact-Checking Article Generation. We seek to generate a full fact-checking article from a claim, its original verdict, and a set of scraped source documents. Our team built a four-stage pipeline that cleans noisy evidence, retrieves and clusters relevant sources, generates the article by conditioning \texttt{Llama-3.1-8B-Instruct} on the original fact-checker verdict, and recovers inline citations through deterministic post-processing. We achieved a mean score of 0.428 and ranked 3rd out of 9 teams for the CLEF 2026 CheckThat! Lab Task 3, compared to a baseline mean score of 0.272. Our code is available on GitHub at https://github.com/dsgt-arc/checkthat-2026-task3.
