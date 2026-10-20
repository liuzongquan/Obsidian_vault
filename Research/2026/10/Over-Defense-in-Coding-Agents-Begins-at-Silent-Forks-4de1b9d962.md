---
title: "Over-Defense in Coding Agents Begins at Silent Forks"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24949"
tags: ["ForkDPO", "编码Agent", "过度防御"]
---

# Over-Defense in Coding Agents Begins at Silent Forks

发现编码Agent的过度防御动作始于不影响结果的“静默分叉”，提出ForkDPO将4B模型过度防御率由70.3%降至58.9%。

[阅读原文](https://arxiv.org/abs/2610.24949)

## 内容

arXiv:2610.24949v1 Announce Type: new
Abstract: Language models behind coding agents are post-trained with outcome rewards, and recent methods concentrate credit on the turns that decide the outcome. We find that defensive actions beyond what a task requires escape both. They begin at silent forks, the turns where every next action leads to the same outcome. Such actions leave the success rate unchanged, and frontier models take the disproportionate branch there in up to 91% of decisive actions under implicit budgets. The most direct fix, a checker in the trajectory reward, reaches these forks only through fully proportionate trajectories, leaving 74% of GRPO groups with identical rewards and behavior unchanged. This motivates a rethink of where learning signals belong, namely where behavior diverges, which a behavioral checker can locate and the outcome cannot. Our method, ForkDPO, contrasts a proportionate and a disproportionate action at the same prefix, at silent forks on both sides of the required behavior. On a test set of unseen repositories, it lowers a 4B model's disproportionate behavior from 70.3% to 58.9%, against 67.7% for DPO at randomly chosen turns, establishing behavioral divergence as a learning signal for how agents act beyond whether they finish. The code is publicly available at https://github.com/Astarojth/silent-forks.
