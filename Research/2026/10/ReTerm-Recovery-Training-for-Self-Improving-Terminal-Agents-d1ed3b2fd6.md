---
title: "ReTerm: Recovery Training for Self-Improving Terminal Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18484"
tags: ["终端智能体", "自恢复", "ReTerm-10K"]
---

# ReTerm: Recovery Training for Self-Improving Terminal Agents

提出ReTerm，通过失败恢复示范SFT与在线RL让终端智能体自我改进，ReTerm-9B在Terminal-Bench 2.0的Pass@1达34.8%，较基座提升14.6点。

[阅读原文](https://arxiv.org/abs/2610.18484)

## 内容

arXiv:2610.18484v1 Announce Type: new
Abstract: Terminal agents have shown strong abilities in complex coding tasks. However, they often struggle to recover from errors during long-running execution (e.g., command errors, faulty implementations), eventually leading to task failures. To this end, we present ReTerm, a self-improving terminal agent trained by learning how to recover from its own failed terminal tasks. To support its training, we construct a customized data pipeline and produce ReTerm-10K, a high-quality dataset that provides effective recovery demonstrations for SFT cold start. Furthermore, we propose ReTerm-GRPO, an online RL algorithm that forks from the agent's own failure states to generate multiple independent self-recovery attempts. By learning from whether these attempts successfully complete the task, the agent self-improves through its own recovery experience. Built on Qwen3.5-9B, our ReTerm-9B achieves 34.8% Pass@1 on Terminal-Bench 2.0, improving over the base model by 14.6 points. Further analysis shows that our method achieves consistently higher recovery rates across diverse error categories compared with standard GRPO training. All code, data and model are released at https://github.com/twothsnd/ReTerm.
