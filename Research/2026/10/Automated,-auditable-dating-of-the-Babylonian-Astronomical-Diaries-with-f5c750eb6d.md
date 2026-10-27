---
title: "Automated, auditable dating of the Babylonian Astronomical Diaries with language models and astronomical tools"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34297"
tags: ["巴比伦日记", "天文断代", "语言模型"]
---

# Automated, auditable dating of the Babylonian Astronomical Diaries with language models and astronomical tools

解析器加语言模型抽取天文记录，结合天文工具为破损泥板排序候选年份，96%命中。

[阅读原文](https://arxiv.org/abs/2610.34297)

## 内容

arXiv:2610.34297v1 Announce Type: cross
Abstract: The Babylonian Astronomical Diaries record the sky over nearly six centuries. Many tablets are broken and have lost their date formula. Experts dated many of them one tablet at a time in the standard edition, Astronomical Diaries and Related Texts from Babylonia (ADART). They used the recorded sky and other evidence, such as year formulas and royal names. Our system automates the astronomical part for all tablets with the same rules. A rule-based parser turns the recorded observations into clauses, short statements with fixed fields. A language model checks them against the text and adds observations that the parser missed. Astronomical tools test the clauses in all 701 years from 626 BCE to AD 75. The system ranks the years by how well they agree with the clauses. The system withholds published dates until its results are final, and the output lists the passages and computed positions behind each candidate year. On 120 dated tablets, the years tied at the top of the ranking include the published year in 96% of cases. For 86 of them, this top group is a single year, the published year in 84. In 119 of the 120, the reported candidate set contains it. For 56 undated entries of ADART IV, the system gives ranked candidate years. For each tablet, the results show how far astronomy alone narrows the year. An interactive page at https://tingyuansen.github.io/Babylonian\_Dating/ follows each tablet and links the code, protocol and results.
