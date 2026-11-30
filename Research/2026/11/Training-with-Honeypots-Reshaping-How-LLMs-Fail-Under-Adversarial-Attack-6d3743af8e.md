---
title: "Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37917"
tags: ["蜜罐训练", "对抗攻击", "安全对齐"]
---

# Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks

提出用蜜罐式低可用性有害回复作硬负样本训练，使模型在防御失效时输出可操作性更低的失败。

[阅读原文](https://arxiv.org/abs/2611.37917)

## 内容

arXiv:2611.37917v1 Announce Type: cross
Abstract: Automated red-teaming of Large Language Models (LLMs) commonly relies on attack success rates (ASR) as a proxy for real-world harm, implicitly assuming that judge-detected violations correspond to actionable risk. In practice, safety judges are imperfect, and outputs that satisfy automated criteria for harm can vary widely in their operational usefulness. In this work, we investigate whether model failure modes can be reshaped so that, when defenses fail, they preferentially produce reduced-actionability outputs rather than highly actionable harm. Inspired by honeypots in computer security, we construct responses that are frequently flagged as harmful by automated judges yet provide limited real-world operational value, and treat them as hard negatives in the safety training pipeline. Our findings show that shaping how models fail under attack can improve overall safety by reducing both the real-world impact and the frequency of harmful failures, and serves as a practical complement to ASR-based evaluations. Our code is available at https://github.com/samuelsimko/training\_with\_honeypots.
