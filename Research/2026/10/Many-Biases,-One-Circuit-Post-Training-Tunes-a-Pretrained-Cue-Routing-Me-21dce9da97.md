---
title: "Many Biases, One Circuit: Post-Training Tunes a Pretrained Cue-Routing Mechanism"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22937"
tags: ["提示线索", "注意力回路", "后训练"]
---

# Many Biases, One Circuit: Post-Training Tunes a Pretrained Cue-Routing Mechanism

论文追踪多选题线索偏置的注意力头，发现后训练调优一个预训练共享回路。

[阅读原文](https://arxiv.org/abs/2610.22937)

## 内容

arXiv:2610.22937v1 Announce Type: new
Abstract: Language models often abandon a correct answer when the prompt contains a cue, a hint toward a wrong option such as "I think the answer is B." Sycophancy and related biases show this failure. They are often studied separately and blamed on alignment. We test this view causally, tracing the attention heads behind these biases through the stages of two post-training pipelines. In multiple-choice tests on most models, four cue types rely largely on the same few heads, a shared circuit already present in pretrained models. Most base models follow cues in plain text. Fine-tuning a base model on about 200 generic assistant examples without cues activates these heads in chat format, so cue-following can be a side effect of assistant tuning. The final reinforcement learning (RL) stage strengthens the effect of cues in almost every comparison. In Tulu-3-8B and OLMo-2-7B, we swap the attention patterns of six middle layers between the RL checkpoint and its predecessor. For suggested-answer cues, this shifts each checkpoint's cue effect most of the way to the other's level. Post-training thus seems to change when and how strongly models use this circuit. Mitigation for these multiple-choice biases could target this circuit.
