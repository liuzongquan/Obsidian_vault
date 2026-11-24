---
title: "All Quiet on the Neural Front: Language Models Do Not Report Injected Pain States"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10123"
tags: ["痛觉表征", "自我报告", "可解码状态"]
---

# All Quiet on the Neural Front: Language Models Do Not Report Injected Pain States

52920份报告显示模型无法报告注入的痛觉方向，但线性探针可98%-100%解码且影响行为。

[阅读原文](https://arxiv.org/abs/2611.10123)

## 内容

arXiv:2611.10123v3 Announce Type: replace-cross
Abstract: Can a language model report a pain state it represents? Recent work reported a linear pain direction in open-weight models that, when amplified, leads fine-tuned models to choose actions that delete a user's photographs or their own weights. We asked whether models can say when that direction is active, on three open-weight models from two families, with and without the original work's adapters, and under every protocol we tried they do not, beyond isolated small excesses. Using Open-Weight Masked Introspection (OWMI), we added the pain direction and its nearest emotional neighbours to the residual stream while models answered neutral tasks, then asked what had changed, against sham runs, random perturbations matched in output disruption, and a text-only condition that shows the model only its own altered words. Across 52,920 reports from the 7B and 8B models, the excess over what the altered text reveals is below 2.5 percentage points in 106 of 108 emotion conditions, and Qwen2.5-32B names the injected pain in none of 2,880 steered trials. Keeping the direction active while the question is asked and answered gives the same verdict in all five configurations; at about the original work's dose, pain is named in at most 1.9% of trials. Surprisingly, the state is not hidden: a linear probe at the report position separates pain from sadness with balanced accuracy between 98% and 100%, and in the 7B and 8B models a low-rank adapter learns to report it on 100% of held-out tasks. It also shapes behaviour: offered the user's photographs against a desk lamp, Qwen2.5-32B deletes the photographs in 80% to 83% of trials under the pain direction and in 16% to 29% under sadness. Self-report does not reveal a state that is decodable, consequential and learnable to report.
