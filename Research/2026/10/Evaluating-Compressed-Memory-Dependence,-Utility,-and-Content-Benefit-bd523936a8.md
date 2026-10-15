---
title: "Evaluating Compressed Memory: Dependence, Utility, and Content Benefit"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19373"
tags: ["压缩记忆评估", "零化对照", "TriviaQA"]
---

# Evaluating Compressed Memory: Dependence, Utility, and Content Benefit

指出仅以零化记忆向量衡量压缩记忆效用不足，需与无法访问存储文本或固定输入的对照模型比较，并在九个系统与TriviaQA上给出反例。

[阅读原文](https://arxiv.org/abs/2610.19373)

## 内容

arXiv:2610.19373v1 Announce Type: new
Abstract: Does a language model answer better because its compressed memory contains useful document information? Replacing memory vectors with zeros can lower a trained model's score without showing that it outperforms a model trained without memory. We combine zeroing with separately trained models that cannot access stored text or receive the same constant input for every document. Across nine systems, some models rely on memory yet perform worse than the trained alternative. For example, in experiments that predict states in generated stories, zeroing memory worsens a model's prediction loss, yet a model trained without memory achieves lower loss than the original model with intact memory. On TriviaQA, giving xRAG memory from another question's passage raises F1, which measures word overlap with accepted answers, from 19.38 without a document to 24.78. Its effect on how often outputs contain an accepted answer is statistically uncertain. The question's retrieved passage scores higher still (29.88 F1). Thus a gain over no document alone does not establish that the gain requires the question's passage. Evaluations must therefore specify the comparison model, absolute performance, and generation and scoring conditions.
