---
title: "TipDex-VTLA: Learning When to Refine Actions with Touch for Dexterous Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25683"
tags: ["TipDex-VTLA", "触觉反馈", "灵巧操作"]
---

# TipDex-VTLA: Learning When to Refine Actions with Touch for Dexterous Manipulation

提出TipDex-VTLA，用视觉可靠性与触觉预测验证门控动作修正，提升灵巧操作光照鲁棒性。

[阅读原文](https://arxiv.org/abs/2611.25683)

## 内容

arXiv:2611.25683v1 Announce Type: cross
Abstract: Changes in illumination can induce action drift in dexterous manipulation even when the physical state remains unchanged. Although existing vision--tactile--language--action (VTLA) policies incorporate tactile feedback, when and how touch refines actions under changing visual conditions remains challenging. We introduce \textbf{TipDex-VTLA}, a VTLA policy that combines estimated visual action reliability and tactile forecast verification to regulate execution-time refinement. Specifically, Visual Action Sensitivity Estimation (VASE) learns visual reliability from a frozen reference policy's action sensitivity to illumination perturbations. Tactile Anticipation and Correction during Execution (TACE) compares predicted and measured touch at matched times and combines the resulting discrepancy with visual reliability to gate bounded feature corrections for unexecuted actions. This effectively helps to refine actions under challenging unseen visual conditions. We evaluate TipDex-VTLA on four real-world dexterous manipulation tasks and the UniVTAC simulation benchmark. TipDex-VTLA trained on data collected under normal visual conditions, achieves average full-task success rates of 87.5% (resp. 73.8%) under normal (resp. challenging unseen) lighting in real-world tasks, significantly outperforming some state-of-the-art methods. We will release the collected data and source code.
