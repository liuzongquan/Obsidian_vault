---
title: "WASD: Writing Agents Steer Dreams"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02446"
tags: ["WASD", "世界动作模型", "机器人"]
---

# WASD: Writing Agents Steer Dreams

提出通过改写世界动作模型想象的未来引导机器人，LIBERO-Recover上OpenWAM从52.2%升至67.0%。

[阅读原文](https://arxiv.org/abs/2612.02446)

## 内容

arXiv:2612.02446v1 Announce Type: cross
Abstract: General-purpose agents offer strong spatial and task reasoning but are too slow for closed-loop control; robotic foundation models (RFMs) act at the control rate but struggle in out-of-distribution states. Combining them is a natural choice but requires a lightweight interface for agents to reliably steer the RFM. We introduce Writing Agents Steer Dreams (WASD), which steers a World Action Model (WAM) by selectively rewriting its imagined future. This interface works across WAMs, improving recovery success by 15.3% absolute over the same correction in language. WASD has two variants: WASD-Zero and WASD-Tune. In WASD-Zero, the agent reads and edits predicted futures once before and once during execution, without retraining. On LIBERO-Recover, it raises OpenWAM from 52.2% to 67.0% and Cosmos from 42.7% to 61.4%, matching oracle guidance with over 40 times fewer tokens than an agent harness. However, even with oracle guidance throughout execution, some failures remain unresolved, suggesting that guidance alone cannot compensate for missing specific execution skills. WASD-Tune therefore additionally incorporates automatically generated successful guided rollouts and a small amount of agent-generated skill data into post-training and calibrates the applicability of runtime guidance, reaching a state-of-the-art 71.8% and exceeding naive post-training (50.1%). Real-robot experiments further demonstrate the effectiveness of the approach. Project website: https://wasd-tasl.github.io/ .
