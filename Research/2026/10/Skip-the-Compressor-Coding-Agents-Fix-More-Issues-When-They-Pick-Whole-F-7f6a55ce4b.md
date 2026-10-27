---
title: "Skip the Compressor: Coding Agents Fix More Issues When They Pick Whole Files"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21073"
tags: ["CQ2-CARE", "代码上下文", "SWE-bench"]
---

# Skip the Compressor: Coding Agents Fix More Issues When They Pick Whole Files

在等token预算下比较整文件选取与压缩/检索，CQ2-CARE在GPT-5.6与Claude Opus 5上分别解决43.7%与46.7%的SWE-rebench问题，领先最优压缩器6.3点。

[阅读原文](https://arxiv.org/abs/2610.21073)

## 内容

arXiv:2610.21073v1 Announce Type: cross
Abstract: A coding agent works on repositories that can be far larger than its context window can hold. Prompt compressors and retrievers offer solutions to this problem, but patching an issue needs two things at once: the files that must change, and their code exactly as written, since the model must reproduce the lines it edits. Retrievers rank code by its similarity to the issue rather than by whether it must change, and compressors delete text to fit the budget. We show that at an equal token budget, an agent resolves more issues when the budget goes to choosing which files to show verbatim, as our simple selector CQ2-CARE does, than when it goes to pruning tokens or retrieving chunks. We fit every context to the same per-issue budget on 300 recent SWE-rebench issues and grade each patch with the benchmark's tests. With GPT-5.6 and Claude Opus 5, CQ2-CARE resolves 43.7% and 46.7% of the issues, 6.3 points more than the best of three compressors with either model, and 9.3 and 12.7 points more than the best of three retrievers. CQ2-CARE even resolves more issues than two methods trained for issue resolution, SweRank (by 0.7 and 1.7 points) and SWE-Pruner (by 2.0 and 7.3). Our analysis shows the defects of the baseline methods: retrievers often miss the files to edit, and compressors keep them but alter their text, so fewer patches apply. Exact-file selection needs no compression model and shows every line as the repository has it, so the model can quote the code it edits.
