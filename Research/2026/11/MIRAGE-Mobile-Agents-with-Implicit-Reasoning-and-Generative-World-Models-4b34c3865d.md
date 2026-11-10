---
title: "MIRAGE: Mobile Agents with Implicit Reasoning and Generative World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.04627"
tags: ["MIRAGE", "移动Agent", "隐式推理"]
---

# MIRAGE: Mobile Agents with Implicit Reasoning and Generative World Models

提出MIRAGE，将显式思维链转为连续隐式推理并对齐未来截图，AndroidWorld上token减少3至5倍、基线提升10.2点。

[阅读原文](https://arxiv.org/abs/2606.04627)

## 内容

arXiv:2606.04627v3 Announce Type: replace
Abstract: Mobile agents are increasingly expected to operate everyday applications from screenshots and language goals, where reliable control requires reasoning over screen affordances, multi-step navigation, and future state changes. However, many agents externalize this computation as long textual chains of thought, which slows interaction, increases supervision cost, and complicates deployment. We introduce MIRAGE, a framework that learns continuous latent reasoning representations from visible textual reasoning traces. MIRAGE transfers explicit reasoning into compact hidden states, enabling the agent to reason internally without decoding long rationales. It also incorporates a generative world-model objective: latent reasoning vectors are aligned with future screenshots, encouraging the agent to anticipate upcoming interface states before acting. This turns hidden computation into both a compressed thought representation and a forward-looking model of environment dynamics. At inference time, MIRAGE reasons in continuous latent space, reducing token generation while improving execution efficiency. On AndroidWorld, MIRAGE matches explicit chain-of-thought supervised fine-tuning in the 4B ablation with a 3-5x lower decoded-token budget and improves a comparable instruction-tuned baseline by 10.2 points; on AndroidControl, it improves action grounding while generating over 75% fewer tokens.
