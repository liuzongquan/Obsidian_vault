---
title: "Base Models Can Reason By Taking a Cue From Training Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.06851"
tags: ["token线索", "推理触发", "Olmo-3"]
---

# Base Models Can Reason By Taking a Cue From Training Data

发现固定起始token线索可使基座模型推理比肩RL版本，如"Okay"令Olmo-3-7B MATH-500从42%升至78%。

[阅读原文](https://arxiv.org/abs/2610.06851)

## 内容

arXiv:2610.06851v2 Announce Type: replace-cross
Abstract: In this paper, we study how training data creates associations between the tokens at the start of a base model's response and the reasoning behavior that follows. First, we demonstrate that fixing particular starting token cues makes a base model's performance competitive with that of its reinforcement learning (RL)-trained counterparts on math and coding. For instance, the cue ".\n\nOkay" raises Olmo-3-7B's MATH-500 pass@1 accuracy from 42% to 78%, while "Alright," raises Qwen3-14B's from 72% to 87%. Second, RL makes these cues more likely, while fixing them recovers much of its performance gain over the base model. Third, we trace the reasoning effects of token cues to the training data. We perform causal data interventions to turn an arbitrary word, such as "chicken", into an effective reasoning cue, or remove an existing cue's effect. A similar edit makes the prompt instruction "Think duck duck goose" as effective as "Think step by step" at eliciting reasoning. We also find that the hidden state representations induced by different cues correlate with different document types from the training set. Finally, we extend our study of token cues with a case study in language model safety, finding that different cues elicit distinct refusal and compliance behaviors that correspond to different types of training data.
