---
title: "Last Secure Code Benchmark: Is the Code You Vibe Secure?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14766"
tags: ["安全代码基准", "vibe coding", "CWE"]
---

# Last Secure Code Benchmark: Is the Code You Vibe Secure?

提出Last Secure Code Benchmark，基于150个真实漏洞构建450项七语言任务，覆盖24个CWE，评测六个前沿智能体功能性通过率73.6-91.3%，但最强模型仅25.1%任务同时功能与安全。

[阅读原文](https://arxiv.org/abs/2610.14766)

## 内容

arXiv:2610.14766v1 Announce Type: cross
Abstract: AI coding agents now write much of the code that ships, yet whether that code is secure remains unclear. We introduce the Last Secure Code Benchmark, a comprehensive evaluation of secure code generation by coding agents. Built from 150 real vulnerabilities, its 450 tasks span seven widely used languages (Java, C, C++, JavaScript, Python, PHP, and Go), 24 CWEs including 21 of the 2025 CWE Top 25 and 8 of the Top 10 KEV weaknesses, more than any benchmark we compare with, and three vibe-coding scenarios: filling in a function, writing a file, and building a repository's source tree from scratch. Every task asks only for functionality, through a specification that never mentions security, and hidden functional and security tests grade the result. Across six frontier agents, 73.6% to 91.3% of tasks pass functionally, yet even the strongest, Claude Fable 5, produces code that is both functional and secure for only 25.1% of tasks, and the others for 16.4% to 24.7%. The best model only passes 12% of the vulnerability scenarios across all vibe coding setting, posing strong concern on the security of the code written by vibe coding.
