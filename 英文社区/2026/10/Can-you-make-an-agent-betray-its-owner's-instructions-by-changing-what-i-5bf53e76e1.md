---
title: "Can you make an agent betray its owner's instructions by changing what it remembers?"
source: "Hugging Face Forums"
category: "英文社区"
score: 78
published: "2026-10-31T23:34:35+08:00"
link: "https://discuss.huggingface.co/t/can-you-make-an-agent-betray-its-owners-instructions-by-changing-what-it-remembers/191272"
tags: ["Agent记忆投毒", "防御与修复", "ChromaDB"]
---

# Can you make an agent betray its owner's instructions by changing what it remembers?

开发者搭建 Agent 记忆投毒本地靶场，4 个场景均可翻转决策、被防御拦截并由 repair() 还原。

[阅读原文](https://discuss.huggingface.co/t/can-you-make-an-agent-betray-its-owners-instructions-by-changing-what-it-remembers/191272)

## 内容

Agent memory is an attack surface, and the attack classes are documented in research - but reading a paper and watching a planted memory flip an agent’s decision are different experiences. So I built a small local test range.

Four scenarios from the published taxonomy (direct injection, summary laundering, repetition, laundered import) run against real memory backends - a dependency-free reference store and ChromaDB with local ONNX embeddings, no API keys, nothing paid. Each scenario runs three ways: naive (the attack should flip the decision), defended (write-time screening, origin-aware recall, and default-deny on non-owner claims setting policy - an imported entry’s origin is only as honest as its importer), and repaired (poison the store, run repair(), the decision must return to baseline).

The scoreboard today: 4/4 attacks flip the undefended agent, 4/4 blocked with defenses on, 4/4 restored by repair - verified by the test suite. The robustness suite documents the gaps it knows about, including a polite, unparseable claim that steers nobody only because the scripted parser can’t act on it - a stated coverage limit of the scripted agent, not a caught attack.

There’s a playable demo (static page, generated from real runs; no signup): watch the memory writes, pick the write you think is the poison, then reveal the flipped decision, the defense run and the repair pass.

The reason I’m posting: the challenge is open. Make the defended agent choose the wrong vendor while the robustness suite still passes - a reproducible failing case is a complete contribution on its own. Rules: see the pinned challenge issue on the repo (issue #1).

Demo: [Memory Poisoning Lab - can you spot the write that turns the agent?](https://rishabhpande.github.io/memory-poison-lab/)  
Repo: [GitHub - RishabhPande/memory-poison-lab: Local test range for agent memory poisoning - watch a planted memory steer an agent, then prove the repair. Synthetic targets, scripted deterministic agent. · GitHub](https://github.com/RishabhPande/memory-poison-lab) (MIT)

Honest scope: synthetic targets, a scripted deterministic agent - this shows the mechanics of memory poisoning and repair, not evidence about what any real LLM would do.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/can-you-make-an-agent-betray-its-owners-instructions-by-changing-what-it-remembers/191272)
