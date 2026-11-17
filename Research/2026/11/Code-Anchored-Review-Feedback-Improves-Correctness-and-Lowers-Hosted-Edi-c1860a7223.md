---
title: "Code-Anchored Review Feedback Improves Correctness and Lowers Hosted Editing Cost on Large R Files"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.12713"
tags: ["FileMark", "代码锚定反馈", "编辑成本"]
---

# Code-Anchored Review Feedback Improves Correctness and Lowers Hosted Editing Cost on Large R Files

实验显示将评审意见锚定到具体代码可降低大R文件托管编辑成本20%–46%并提升正确率。

[阅读原文](https://arxiv.org/abs/2607.12713)

## 内容

arXiv:2607.12713v2 Announce Type: replace-cross
Abstract: Tokens drive the cost and latency of generative AI (GAI) code editing, and correctness decides whether an edit is useful. We study how the format of a reviewer's feedback, a human-AI collaboration (HAIC) channel, impacts both. In a paired experiment on 36 synthetic base-R tasks with seven models, the same requested changes were delivered as a holistic list (control) or as the export of FileMark (treatment). That code-review extension anchors each comment to the code it concerns and quotes it. For the typical task, total tokens changed by -4.2% to +14.7% across models, while output tokens fell by 14.7% (Claude Opus) and 50.5\% (Claude Sonnet). Since an output token costs five times as much as an input token, the hosted cost of an edit on files over 100 lines fell by 20.0% (Opus) and 46.3% (Sonnet). The treatment raised the correct-run share of four of five local models by 24% to 46%. A decomposition experiment places these gains in the format, not the wording, and mostly in the quoted code. Misplaced anchors cut correctness sharply. Code-anchored feedback thus lowers hosted editing cost on large R files and makes weaker models more correct, provided the anchors are accurate.
