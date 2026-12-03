---
title: "PaperAnchor: Trust the Writing Agent, Recompute Its Numbers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39561"
tags: ["PaperAnchor", "数字复算", "Claude Code插件"]
---

# PaperAnchor: Trust the Writing Agent, Recompute Its Numbers

为论文中每个数字附可执行复算脚本，作为插件在编辑时校验，可消除植入错误。

[阅读原文](https://arxiv.org/abs/2611.39561)

## 内容

arXiv:2611.39561v2 Announce Type: replace
Abstract: In agentic science, coding agents act as AI scientists: they write research papers from their repositories and revise them under a large language model (LLM) reviewer, yet nothing in this loop checks that the numbers they type follow from the data. We introduce PaperAnchor, a check that runs at each edit. For every number it writes, the agent also writes a short recipe, a few lines of Python that return the unrounded value from the raw data, and a Claude Code hook reruns it as soon as the number is typed. To find where such a check belongs, we build AnchorBench, a testbed of recent arXiv papers, real repositories, hand-checked numbers, and papers seeded with errors that favor the paper's own method, and we compare five placements of a number check against no check and a placebo. When five numbers are wrong, LLM reviewers quote them in more than nine of ten reviews, yet lower their score by at most about 3 points out of 100. Offered as a tool to our main writer, the check leaves as many planted errors as no check, and how many remain varies by writer. Run by itself at the edit, as feedback, as a blocking gate, or by generating the number from its recipe, it removes every planted error, and feedback does so for writers of three sizes and for a writer instructed to keep its results favorable. A number check should recompute the value, and in our study it worked when it ran without being asked. We release PaperAnchor as a Claude Code plugin, a command-line tool, and a git pre-commit hook. Project website: https://scientistcrew.github.io/paperanchor/
