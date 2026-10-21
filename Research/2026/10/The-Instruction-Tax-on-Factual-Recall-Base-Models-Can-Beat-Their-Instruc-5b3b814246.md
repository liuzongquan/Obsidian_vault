---
title: "The Instruction Tax on Factual Recall: Base Models Can Beat Their Instruction-Tuned Counterparts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28407"
tags: ["指令税", "事实召回", "LM-KBC"]
---

# The Instruction Tax on Factual Recall: Base Models Can Beat Their Instruction-Tuned Counterparts

在LM-KBC 2026任务中，基座模型用文本补全提示达0.6836分，高于指令微调模型的0.5681，作者称此现象为指令税，并指出其源于模型权重而非提示方式。

[阅读原文](https://arxiv.org/abs/2610.28407)

## 内容

arXiv:2610.28407v1 Announce Type: cross
Abstract: We present our solution to the AKBC LM-KBC 2026 Shared Task, where we achieved a score of 0.6836 on the official leaderboard, more than double the baseline of 0.2964. This task requires generating all possible objects for subject-relation pairs using a language model with up to 32 billion parameters, with no retrieval or fine-tuning involved. We show that the prompting methodology is as important as the model architecture: while the instruction-tuned model version achieves 0.5681 with its chat interface, the base model achieves 0.6836 when prompted using text completion. Thus, instruction tuning decreases factual recall; we refer to this effect as the instruction tax, which is caused by the model's weights rather than the prompting method. Our final solution is fairly straightforward: we prompt the base model with some examples from the training data, generate 64--256 outputs, and retain only the repeated ones. Two specialized methods are then applied for each relation: one improves the recall of large answer sets, and the other verifies a person's vitality before predicting their place of death.
