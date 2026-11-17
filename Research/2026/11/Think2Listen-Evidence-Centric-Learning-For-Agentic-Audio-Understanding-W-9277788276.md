---
title: "Think2Listen: Evidence-Centric Learning For Agentic Audio Understanding With LALMS"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21083"
tags: ["Think2Listen", "音频推理", "证据驱动Agent"]
---

# Think2Listen: Evidence-Centric Learning For Agentic Audio Understanding With LALMS

提出以证据为中心的音频理解框架，让音频大模型主动求证声学线索，整体准确率提升5.08%至17.67%。

[阅读原文](https://arxiv.org/abs/2611.21083)

## 内容

arXiv:2611.21083v1 Announce Type: cross
Abstract: Recent advances in large audio-language models (LALMs) have broadened audio understanding across speech, sound, and music, with tool-based agents further supporting these tasks by invoking predefined audio tools. However, a persistent gap remains between perceiving acoustic content and using it as evidence for reasoning: recognizing what is audible does not ensure that a model can identify which cues resolve an uncertain decision. To bridge this gap, we propose Think2Listen, an evidence-centric learning framework for agentic audio understanding. Guided by evidence before commitment, Think2Listen couples iterative reasoning with a targeted LALM interaction to actively seek acoustic cues that distinguish competing hypotheses and revise candidate judgments based on the observations returned. It learns what to ask, how to use evidence, and when to stop, using observation-induced changes in candidate-state to inform training credit. Extensive evaluations on two benchmarks spanning seven audio categories demonstrate that Think2Listen achieves (I) enhanced multi-step audio reasoning, with gains in overall accuracy of 5.08%--17.67% over competing audio agents; and (II) improved audio understanding and reasoning across speech, sound, and music, boosting overall accuracy by 2.29%--13.10% over the corresponding baselines. The source code is available at https://github.com/JinWang79/Think2Listen.
