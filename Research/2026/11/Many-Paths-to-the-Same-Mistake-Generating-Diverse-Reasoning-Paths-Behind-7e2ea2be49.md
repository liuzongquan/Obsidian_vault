---
title: "Many Paths to the Same Mistake: Generating Diverse Reasoning Paths Behind the Same Student Mistake"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18609"
tags: ["学生错误模拟", "推理路径", "生成过滤"]
---

# Many Paths to the Same Mistake: Generating Diverse Reasoning Paths Behind the Same Student Mistake

论文提出生成-过滤流水线，生成多样且真实的学生错误推理路径，并用前向一致性和LLM评审筛选。

[阅读原文](https://arxiv.org/abs/2611.18609)

## 内容

arXiv:2611.18609v1 Announce Type: new
Abstract: Realistic evaluation of AI systems requires user simulators that capture not only cooperative behavior, but also the errors and variability that arise in real interactions. In educational technology, simulating step-by-step flawed student reasoning is essential, yet datasets mapping these pathways are scarce, and Large Language Models (LLMs) often auto-correct rather than sustain simulated mistakes. To address this, we present a generate-and-filter pipeline that produces diverse and realistic student error traces. Our approach utilizes forward consistency, a metric verifying if a flawed reasoning trace can be used to recover the student's actual incorrect answer, paired with an LLM-as-a-judge to ensure realism. Our evaluation suggests that while many LLMs struggle to maintain incorrect reasoning mid-trace, smaller supervised fine-tuned models successfully capture these divergent paths. This work provides a framework for high-fidelity error trace generation, advancing realistic, non-cooperative user simulation.
