---
title: "ReproBAIT: Can coding agents build their own biological AI tools?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.19810"
tags: ["ReproBAIT", "编码Agent", "工具复现"]
---

# ReproBAIT: Can coding agents build their own biological AI tools?

提出ReproBAIT评测，考察编码智能体仅凭有限信息重建生物AI工具的能力，发现复杂工具无法复现且存在记忆化迹象。

[阅读原文](https://arxiv.org/abs/2610.19810)

## 内容

arXiv:2610.19810v2 Announce Type: replace
Abstract: Large language models are increasingly competent at leveraging scientific knowledge and existing computational tools to execute complex workflows. At present, little information exists on their ability to reconstruct tools when given limited descriptions of such tools. We introduce an evaluation titled ReproBAIT (Reproducing Biological AI Tools), which measures the ability of coding agents to design, implement, and train biological AI tools taken from published research across a range of information access conditions. The coding agent is securely sandboxed without internet access and receives training data, a fixed time and compute budget, and limited information about the tool to replicate. We then score the reproduced biological AI tool based on its performance (tool-specific metrics) on held-out data or generated outputs. We evaluated selected functionalities of a set of biological AI tools of varying complexities: ProteinMPNN, an inverse protein folding tool, RFdiffusion3, restricted here to unconditional protein-backbone generation, and a closed-source molecular design tool. We institute a methodology to check for memorisation, as the open source tools may have been included in models' pretraining corpus. Across a range of leading closed- and open-weight coding agents, we find substantial reproduction capability on some tasks, though no clear reproduction of the most complex tool we evaluate. We find moderate evidence consistent with memorisation, varying across coding agents. These results suggest that tool developers may need to be increasingly cautious when releasing information about the tools publicly; re-creation of selected functionalities, based on such information could undermine a tool's commercial value or weaken dual-use managed access strategies.
