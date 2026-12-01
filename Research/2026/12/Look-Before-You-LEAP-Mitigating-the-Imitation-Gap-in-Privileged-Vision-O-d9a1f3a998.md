---
title: "Look Before You LEAP: Mitigating the Imitation Gap in Privileged Vision On-Policy Distillation with Verifiable Rewards"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38015"
tags: ["LEAP", "特权视觉蒸馏", "工具调用"]
---

# Look Before You LEAP: Mitigating the Imitation Gap in Privileged Vision On-Policy Distillation with Verifiable Rewards

提出LEAP，将特权视觉蒸馏从答案模仿转为主动获取证据，4B/9B上比Vision-OPD高5.49/3.49点并保留87%缩放调用。

[阅读原文](https://arxiv.org/abs/2611.38015)

## 内容

arXiv:2611.38015v1 Announce Type: new
Abstract: Multimodal Large Language Models (MLLMs) struggle with fine-grained visual understanding, where decisive evidence is easily overlooked. Recent privileged vision on-policy distillation (OPD) trains a full-image student to imitate a teacher given privileged visual evidence (e.g., an enlarged ground-truth crop view). However, token-level imitation transfers the teacher's confident answering behavior instead of perceptual access. This induces a two-level imitation gap: an end-to-end yes-bias, in which the student affirms false visual claims more often than its base model, and behavior-level suppression of native tool use. To let the student acquire the teacher's view from its own image instead of imitating across the gap, we propose LEAP (Learning to Equalize Access to the Privileged View), shifting privileged distillation from passive answer imitation to active evidence acquisition. LEAP factorizes one policy into trigger, tool-call, and answer tokens, each with its own supervision: the student's direct-answer failures calibrate when to look, overlap with the evidence region rewards where it looks, and contrastive privileged distillation teaches what to answer. Across six fine-grained benchmarks, LEAP improves over Vision-OPD by 5.49 points at 4B and 3.49 at 9B and on average outperforms prior privileged distillation, agentic ``Thinking with Images'' methods, closed-source models, and larger open-source models. It mitigates the imitation gap by cutting false affirmations below the released methods, preserving 87% native zoom calls, matching ground-truth evidence views on ZoomBench with self-acquired views, and transferring zero-shot to remote sensing. Code and models will be released at https://github.com/Da1daidaidai/LeapOPD.
