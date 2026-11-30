---
title: "Beyond Majority Vote: Judge-Guided Test-Time Reinforcement Learning for Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36766"
tags: ["测试时RL", "Judge奖励", "VLM"]
---

# Beyond Majority Vote: Judge-Guided Test-Time Reinforcement Learning for Vision-Language Models

用冻结VLM上的LoRA裁判替代多数投票奖励做测试时强化学习，在识别偏移和VQA基准显著提升。

[阅读原文](https://arxiv.org/abs/2611.36766)

## 内容

arXiv:2611.36766v1 Announce Type: new
Abstract: Test-time reinforcement learning (RL) adapts a vision-language model (VLM) to a new distribution using only unlabeled questions, typically by rewarding the answer that most of the model's samples agree on. This works on multiple-choice questions, where the prompt lists candidate answers, but often fails on open-ended ones, where the model must produce the answer itself: a correct answer the model already samples can lose the vote to a frequent mistake, and RL then reinforces the mistake. On six ImageNet and DomainNet distribution shifts, this agreement reward lowers open-ended recognition accuracy below the unadapted model on five shifts for Qwen2.5-VL-7B and on all six for InternVL3.5-8B. We instead reward each answer by combining how often it is sampled with the score of a learned judge: a LoRA adapter on the same frozen VLM that checks each candidate against the image and question. Even without test-time RL, the source-trained judge improves answer selection over majority voting on every recognition shift and VQA benchmark for both models. As an RL reward, it beats the agreement reward on all six recognition shifts and eight VQA benchmarks, including benchmarks it never saw, by 17.4 (recognition) and 9.8 (VQA) points on average for Qwen and 15.6 and 8.2 for InternVL. A judge trained once on labeled source data is thus a more reliable reward for test-time RL than agreement, and the adapted model needs no judge at inference. Code is available at \href{https://github.com/ParsaKhani/test\_time\_RL}{\texttt{github.com/ParsaKhani/test\\_time\\_RL}}.
