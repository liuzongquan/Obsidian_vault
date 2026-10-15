---
title: "Likelihood Is Not Authorship: Can We Reliably Measure Human Contribution in AI-Assisted Writing?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19767"
tags: ["AI文本检测", "人类贡献度", "Specificity Padding"]
---

# Likelihood Is Not Authorship: Can We Reliably Measure Human Contribution in AI-Assisted Writing?

指出基于提示预测性的作者贡献度量易被操纵，提出SPECIFICITY PADDING使仅含标题的请求看起来更像人类写作，同一文章可在85%与15%人类贡献间波动。

[阅读原文](https://arxiv.org/abs/2610.19767)

## 内容

arXiv:2610.19767v1 Announce Type: new
Abstract: AI-text detection generally asks whether a machine wrote a text. As AI becomes an increasingly integral and accepted part of writing, the more relevant question is no longer whether AI was used, but how much of the text reflects human contribution. A prominent line of work estimates this by measuring how predictive a person's prompt is of the final text. We show that this measure can be easily manipulated. We introduce SPECIFICITY PADDING that simply asks the model to copy a few random IDs from the prompt, and that alone makes a title-only request look more human than one that supplies the article's key ideas. A context-swap audit then holds each document fixed, and only shows or hides the IDs to the evaluator. The score of the unchanged text swings by a third to half of its scale, and it rises for every document we test, on news and scientific abstracts, across varied LLMs from 3.8B to 753B parameters. The same articles can average 85\% human or 15\% human depending only on which prompt is on record, and even with no prompt at all, the output-only variant rewards the random strings themselves. An exact identity, the credit ledger, explains why. The score is a surprisal-weighted average over the text, so rare strings that the context makes copyable collect the credit, whatever they mean. A two-point bound marks a deeper limit. If the prompt could have been machine-written, every transcript-only method must, in the worst case, miss by half the contribution at stake. Likelihood-based scores alone cannot reliably establish human contribution without evidence of what the person added and how the text was produced.
