---
title: "ChiProgramBench: Can LLM Agents Rebuild Efficient Circuits from Pin-Level Experiments?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31082"
tags: ["电路重建", "引脚实验", "LLM智能体"]
---

# ChiProgramBench: Can LLM Agents Rebuild Efficient Circuits from Pin-Level Experiments?

发布18项从引脚实验重建电路的基准，黑盒和功能引导全通过率仅12.0%和14.8%。

[阅读原文](https://arxiv.org/abs/2611.31082)

## 内容

arXiv:2611.31082v1 Announce Type: new
Abstract: Understanding a system that can be run but not inspected is a core engineering skill: one designs experiments, forms hypotheses about hidden state and timing, discards those that observations refute, and finally builds a replacement that works and is efficient. To evaluate this capability of LLM agents in the hardware domain, we present ChiProgramBench, 18 tasks derived from open-source processors, accelerators, codecs, transforms, interconnects, and control circuits. Agents can only drive and read the pins of a hidden, stateful simulated reference, then submit a gate-level netlist made of public library cells. Agents work in two settings: black-box discovery gives only anonymized functional pins and the interfaces of fixed memories, while function-guided reconstruction adds the circuit's purpose and each pin's role. Hidden test cases compare outputs with the reference cycle by cycle; power, delay, and area earn credit relative to the reference only when every case passes. Across 432 trials of 6 LLM agent configurations, successful agents recover algorithms and numerical conventions, yet only 12.0% of black-box and 14.8% of function-guided trials pass every case. Function-guided reconstruction raises the mean functional score, the cycle-weighted share of passed cases, from 24.6% to 30.9%. Of the 58 fully passing designs, only three improve on the reference's combined power, area, and delay, so behavioral recovery and efficient implementation remain distinct challenges.
