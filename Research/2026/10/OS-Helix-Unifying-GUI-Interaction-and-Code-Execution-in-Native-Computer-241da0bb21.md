---
title: "OS-Helix: Unifying GUI Interaction and Code Execution in Native Computer-Using Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22234"
tags: ["OS-Helix", "计算机使用Agent", "GUI代码统一"]
---

# OS-Helix: Unifying GUI Interaction and Code Execution in Native Computer-Using Agents

提出端到端多模态计算机使用Agent OS-Helix，统一GUI动作与代码执行，OSWorld-Verified达66.44%成功率。

[阅读原文](https://arxiv.org/abs/2610.22234)

## 内容

arXiv:2610.22234v1 Announce Type: cross
Abstract: Real desktop automation is neither purely visual nor purely programmatic. Agents must understand user-facing interfaces while efficiently manipulating files, scripts, and system state. However, native GUI/code coordination cannot be obtained by prompt-level tool composition. In our preliminary experiments, naively adding a code tool degrades a GUI agent, revealing that GUI/code routing must be internalized through training on high-quality hybrid data. We present OS-Helix, an end-to-end trained multimodal computer-using agent that unifies GUI actions and code execution in one action space. To construct the required supervision, we introduce application-artifact composition, pairing desktop applications with authentic file artifacts to instantiate executable Ubuntu states, and a decoupled instruction/evaluator generation pipeline that produces environment-grounded tasks whose final states can be verified regardless of the solution modality. We cold-start the policy with SFT on filtered hybrid data and further improve it through online RL in live desktop environments. For RL, we propose Step-balanced GSPO, which aggregates importance weight by action step rather than raw assistant tokens to prevent long code actions from dominating heterogeneous-action optimization. On OSWorld-Verified, OS-Helix-27B and OS-Helix-35B-A3B achieve relative improvements of 35.0% and 33.7% over their matched Qwen3.5 hybrid baselines, while OS-Helix-27B-RL further improves by 42.9% to reach 66.44% success. Ablations provide evidence consistent with contributions from learned GUI/code coordination, scalable verifiable supervision, and action step balanced optimization, while demonstrating cross-platform transfer on WindowsAgentArena. Our project homepage is at https://os-copilot.github.io/OS-Helix/.
