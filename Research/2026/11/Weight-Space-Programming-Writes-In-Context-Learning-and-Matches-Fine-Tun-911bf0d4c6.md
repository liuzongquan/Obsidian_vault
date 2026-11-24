---
title: "Weight-Space Programming Writes In-Context Learning and Matches Fine-Tuning in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26841"
tags: ["权重空间编程", "ICL"]
---

# Weight-Space Programming Writes In-Context Learning and Matches Fine-Tuning in Language Models

论文研究前沿模型读取并编辑另一网络权重，使弱模型无需提示即达到上下文学习与微调同等准确率。

[阅读原文](https://arxiv.org/abs/2611.26841)

## 内容

arXiv:2611.26841v2 Announce Type: replace
Abstract: Weight-space programming is a frontier language model's recently reported ability to read another network's weights and edit them without gradient descent. We investigate how examples can provide a weight update so that a weaker language model performs the task with nothing in the prompt, and study what the updates are. Our experiments cover six tasks, four frontier editors and three families of weaker language models, without the editors being told anything about in-context learning (ICL). In most runs, the editors measure the ICL task vector, the shift the examples cause in the residual stream at the final prompt token, and write it into the weights, at its sparsest into near-silent MLP units keyed to the prompt format. Results reach the accuracy of ICL and fine-tuning on the same examples, LoRA included, usually leaving perplexity untouched, with worse performance under changes of wording. We also qualify the comparison by counting unfinished runs, observing that one editor falls below fine-tuning; held only to the seen examples, without task pairs of their own, only the strongest editor has similar performance. Given a task and unlabelled inputs, that editor writes its own examples and does nearly as well on unseen items as with labels.
