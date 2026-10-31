---
title: "Clean Sheets and Checkpoints: Evidence Complexity for Certifying Sequential Agent Risk"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39124"
tags: ["智能体风险", "审计认证", "顺序里程碑"]
---

# Clean Sheets and Checkpoints: Evidence Complexity for Certifying Sequential Agent Risk

建立顺序智能体危险能力评估的零响应认证模型，给出最优审计分配与交叉证书。

[阅读原文](https://arxiv.org/abs/2610.39124)

## 内容

arXiv:2610.39124v1 Announce Type: cross
Abstract: Dangerous-capability evaluations often test an AI agent from prepared states at ordered milestones. A clean sheet records no successes. What it certifies about a campaign of $B$ attempts depends on what a failed attempt erases. We model the task as a chain of $k$ milestones divided into checkpoint segments and ask how many zero audit responses certify, at level $\alpha$, a completion probability of at most $\epsilon$. For segments chosen before the audit, counting possible completion windows gives a certificate for any specified budget. The bound also covers adaptive deployment processes that follow the chain's transitions, provided their success probabilities after every complete history are capped by the corresponding audit success probabilities. The audit does not test this transport assumption. In rare-risk phase interiors, each segment is either rarely completed within the budget (active) or nearly always completed (free). The minimum expected number of zero responses is asymptotic to $\log(1/\alpha)\,(B^a/(a!\,\epsilon))^{1/K\_A}$, where the $a$ active segments contain $K\_A$ milestones and are those at least as long as a budget-dependent threshold. The certificate attains this constant. Every asymptotically optimal evaluator must divide its expected response count equally among active milestones in the limit, with a vanishing share elsewhere. Where a single segment passes from active to free, each of its milestones receives a smaller limiting share than an active milestone; a crossover-aware certificate attains the optimal constant. For selected segments with known or unqueried prefix steps, counting failed cycles can sharpen the certificate.
