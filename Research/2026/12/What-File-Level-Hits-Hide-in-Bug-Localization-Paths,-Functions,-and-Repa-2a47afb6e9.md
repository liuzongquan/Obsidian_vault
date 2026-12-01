---
title: "What File-Level Hits Hide in Bug Localization: Paths, Functions, and Repair"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38872"
tags: ["缺陷定位", "文件级命中", "修复"]
---

# What File-Level Hits Hide in Bug Localization: Paths, Functions, and Repair

研究文件级缺陷定位命中后仍难确定证据、待改函数与可修复性，显示路径名称会显著影响重排与修复表现。

[阅读原文](https://arxiv.org/abs/2611.38872)

## 内容

arXiv:2611.38872v1 Announce Type: cross
Abstract: When a bug localizer ranks a reference-changed file first, benchmarks record a success. For a developer or repair agent, however, finding that file leaves open what evidence drove the choice, which function needs to change, and whether it leads to a working fix. Changing only displayed paths - to opaque identifiers or plausible names from unrelated repositories - while holding issue reports, candidate pools, and short code previews fixed separates naming cues from code use. Rerankers trained with and without code previews score alike on original paths yet diverge sharply once names vanish, and plausible wrong paths redirect code-visible rerankers while code stays in view. Localizers that search and open complete files also diverge under opaque paths: a path-first pipeline collapses and some tool-using systems drop sharply, whereas another holds steady. Downstream, file hits routinely miss the changed function under name-and-summary scoring even when an eligible target sits in the candidate pool, with accuracy shifting markedly across scoring interfaces and code visibility. In separate repair settings, finding that function strongly tracks passing tests when a fixer must edit only a supplied function, yet remains uncertain when it receives the whole file and chooses where to edit. File-level recall therefore conflates matching filenames with reading source code, and leaves both the function to edit and a working fix unresolved.
