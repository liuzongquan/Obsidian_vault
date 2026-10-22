---
title: "Where Should a Stuck Agent Spend Its Next Tokens? Causal Attribution of Inference-Time Resources"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28834"
tags: ["Banzhaf归因", "推理时预算", "代码修复"]
---

# Where Should a Stuck Agent Spend Its Next Tokens? Causal Attribution of Inference-Time Resources

提出BRA框架量化推理时资源对失败智能体修复的边际贡献，发现前沿模型选择反馈的比例高但收益低于随机。

[阅读原文](https://arxiv.org/abs/2610.28834)

## 内容

arXiv:2610.28834v1 Announce Type: cross
Abstract: Inference-time scaling is often treated as a token-budget problem, but a failed coding agent can seek qualitatively different resources: computation, information, or feedback. We introduce Banzhaf Resource Attribution (BRA), a controlled factorial framework that measures each resource's marginal contribution to repair and its interactions while holding the failed state and revision protocol fixed. We evaluate six models on 194 function-level failures from MBPP+ and HumanEval+ and 126 repository-level failures from SWE-bench Verified. Task-relevant specifications consistently improve repair, whereas public-test feedback provides small gains and retrieved code little to none. The value of additional computation declines with model capability, while information remains useful; resource channels largely exhibit diminishing returns, although complementary information can reinforce itself. Yet three of four frontier models select feedback in 95-100% of cases and obtain lower gains than uniform random resource selection. BRA thus exposes a gap between the resources agents prefer and those that measurably improve repair.
