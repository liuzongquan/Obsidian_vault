---
title: "Learning to Formalize: Bridging Open-Ended Workloads and Fast Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36595"
tags: ["形式化器", "决策模型", "CALVIN"]
---

# Learning to Formalize: Bridging Open-Ended Workloads and Fast Decision Models

训练小型候选形式化器把开放式任务转为候选列表交由冻结决策模型选择，任务成功率由11.8%升至52.6%。

[阅读原文](https://arxiv.org/abs/2610.36595)

## 内容

arXiv:2610.36595v1 Announce Type: new
Abstract: Decision models offer fast choices over sup- plied alternatives, while general-purpose large language models interpret open-ended tasks through flexible generation and reasoning at the cost of sequential decoding. Many work- loads expect a generative backend to determine what can be done and therefore provide no well-defined candidate list. We bridge this in- terface gap with a small candidate formalizer trained on offline teacher-generated lists. The formalizer constructs explicit, validated alter- natives from task context, and a frozen deci- sion model selects an entry. A motivating com- parison with official TypeSafe Jev-1.13.0 on 200 CALVIN-D test episodes reports 11% suc- cess with generic motions versus 46.5% with DeepSeek V4 Flash pose candidates. Sepa- rately, a six-arm privileged-state evaluation on 1,011 CALVIN-D validation annotations finds that a locally deployed decision model can achieve at most 52.6% task success rate with the fine-tuned formalizer, compared with 11.8% without it, and the end-to-end latency is kept to 2.09 s, whereas Qwen3.5-27B is 3.67 s with the exact experiment setting.
