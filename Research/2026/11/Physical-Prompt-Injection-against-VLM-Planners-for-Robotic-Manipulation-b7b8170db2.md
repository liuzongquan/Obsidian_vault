---
title: "Physical Prompt Injection against VLM Planners for Robotic Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.05715"
tags: ["物理提示注入", "VLM规划器", "机器人安全"]
---

# Physical Prompt Injection against VLM Planners for Robotic Manipulation

研究针对VLM机器人规划器的物理提示注入，在5670次试验中最高攻击成功率达29.4%。

[阅读原文](https://arxiv.org/abs/2608.05715)

## 内容

arXiv:2608.05715v2 Announce Type: replace-cross
Abstract: Vision-Language Models (VLMs) are increasingly deployed as planners in robotic systems, where they translate natural-language commands into executable actions grounded in visual scene understanding. This tight coupling between perception and instruction-following introduces a new attack surface: adversarial text placed within the robot's visual field can act as an indirect prompt injection into the VLM's reasoning stack. We present a systematic study of physical prompt injection attacks against VLM-controlled sorting, introducing a four-category taxonomy, indirect signage, task redefinition, authority impersonation, and conflict injection, instantiated as a benchmark of 20 attack prompts evaluated across three physical scene layouts and three command formulations that vary in destination specificity and rule explicitness. Across 5,670 trials on three frontier VLMs (GPT-4o, Gemini 2.5 Flash, Qwen3-VL-32B), attacks succeed at 27.0%, 29.4%, and 5.0% respectively, with authority-impersonating and negation attacks transferring across all three models. Analysis of reasoning traces reveals that mention of the note is near-necessary for compromise but far from sufficient: models differ substantially in both how often they attend to in-scene text and how often they defer to it when they do, decomposing cross-model robustness into perceptual attention and policy compliance. We evaluate three simple mitigations: prompt-based defense, two-stage verification, and pre-processing text masking. Our findings show that VLM-controlled manipulation is meaningfully vulnerable to human-readable physical signage, and that simple defenses substantially reduce risk, though defense choice involves trade-offs. The defenses preserve general task capabilities in our benchmark, but they may impair tasks that require reading in-scene labels.
