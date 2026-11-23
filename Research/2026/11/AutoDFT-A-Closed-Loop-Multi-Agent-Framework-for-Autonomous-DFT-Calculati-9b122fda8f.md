---
title: "AutoDFT: A Closed-Loop Multi-Agent Framework for Autonomous DFT Calculations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.26179"
tags: ["AutoDFT", "多智能体", "DFT计算"]
---

# AutoDFT: A Closed-Loop Multi-Agent Framework for Autonomous DFT Calculations

提出AutoDFT闭环多智能体框架，将LLM推理嵌入DFT全流程，在VASPBench上达到94.1%任务成功率。

[阅读原文](https://arxiv.org/abs/2605.26179)

## 内容

arXiv:2605.26179v3 Announce Type: replace-cross
Abstract: Density functional theory (DFT) serves as the basis for computational discovery in materials science and chemistry, yet each calculation demands extensive human effort: adjusting algorithms when convergence stalls, revising plans when unexpected physics emerges, and inserting steps as intermediate results reshape the problem. Existing LLM-based agents automate only the initial planning stage, producing a full execution plan upfront and leaving all subsequent adaptation to hand-crafted rules. As a result, these workflows remain fragile, do not generalize well beyond pre-planned scenarios, and often require expert intervention when failures or unexpected intermediate results require changes to the calculation path. Here, we introduce AutoDFT, a closed-loop multi-agent framework that embeds LLM reasoning into every stage of the DFT lifecycle, where a strategic planner produces a skeletal plan of step objectives; a step planner generates numerical parameters just in time from preceding results; and a monitor-recover-reflect cycle diagnoses failures, repairs them, and revises the plan when the evidence justifies it. We demonstrate both breadth and depth: breadth on VASPBench, a purpose-built benchmark spanning 34 tasks and 9 DFT calculation types, where AutoDFT achieves 94.1% task-level success with GPT-5.2; and depth on established materials databases, where AutoDFT produces quantitatively reliable property predictions across electronic, magnetic, and energetic properties. By closing the loop between planning and execution, AutoDFT enables experimentalists without deep computational expertise to obtain reliable first-principles results. Our code is available at https://github.com/penghui-yang/AutoDFT.
