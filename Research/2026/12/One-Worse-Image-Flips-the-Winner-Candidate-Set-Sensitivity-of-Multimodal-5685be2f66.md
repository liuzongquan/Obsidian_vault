---
title: "One Worse Image Flips the Winner: Candidate-Set Sensitivity of Multimodal Judges and Swap-Pair Rewards for Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38264"
tags: ["Swap-Pair", "多模态评判", "候选集敏感"]
---

# One Worse Image Flips the Winner: Candidate-Set Sensitivity of Multimodal Judges and Swap-Pair Rewards for Image Generation

发现多模态评判存在候选集敏感性，提出Swap-Pair成对比较奖励，best-of-N与GRPO训练效果均提升。

[阅读原文](https://arxiv.org/abs/2611.38264)

## 内容

arXiv:2611.38264v1 Announce Type: new
Abstract: Multimodal large language models judge text-to-image generation, both to pick the best of several samples and to reward the generative model during fine-tuning. Pointwise judging rates each image alone, too coarsely to separate close candidates, whereas listwise judging shows all candidates in one message so that the judge can compare them. We find that adding an image that loses to two candidates, A and B, in two-image comparisons can switch the listwise pick from A to B, an effect we call candidate-set sensitivity. On each of five open-weight judges, such images change the winner in 22-31 percentage points more candidate sets than near-identical copies of one worse image, a control for chance. The flaw also appears among the rollouts of one GRPO group, where exchanging a rollout that loses every comparison changes the listwise pick among the others. To pick better samples and train better generative models with the same judge, we propose Swap-Pair, which keeps the direct comparison of listwise judging but never shows the judge a third image. It asks about each pair in both orders, drops a candidate whenever some rival beats it and also beats every candidate it beats, and ranks the rest by wins. Adding such a candidate thus provably leaves the winner unchanged, and candidate-set sensitivity all but disappears on every judge. In best-of-N selection, the Swap-Pair pick scores higher on HPSv2.1 and under human ratings than the pick of any other way of asking the judge. As the GRPO reward, Swap-Pair trains a better generative model than the pointwise, listwise and one-order pairwise rewards of the same judge, with an HPSv2.1 win rate over the base model 11.4 points above that of the listwise reward. People prefer its images, and the lead is larger after longer training and holds at the batch size of a published configuration, on FLUX.1-dev and on benchmarks that no reward optimises.
