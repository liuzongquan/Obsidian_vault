---
title: "Research Release: Formalize or Lose It — Experimental Results on Executable Oversight in Agent Swarms"
source: "Hugging Face Forums"
category: "英文社区"
score: 83
published: "2026-11-23T08:05:47+08:00"
link: "https://discuss.huggingface.co/t/research-release-formalize-or-lose-it-experimental-results-on-executable-oversight-in-agent-swarms/192381"
tags: ["Agent Swarm", "可执行监督", "故障注入"]
---

# Research Release: Formalize or Lose It — Experimental Results on Executable Oversight in Agent Swarms

研究审计84条多智能体监督规则，发现46%仅为自然语言提示，并用故障注入与约1150次模型调用验证可执行约束的边界。

[阅读原文](https://discuss.huggingface.co/t/research-release-formalize-or-lose-it-experimental-results-on-executable-oversight-in-agent-swarms/192381)

## 内容

We are sharing the results of our recent research project, **Formalize or Lose It**, along with its preprint, implementation, experimental datasets, and reproducibility materials.

### What we accomplished

**1. A systematic audit of multi-agent supervision**

* Audited 84 oversight rules.
* Found that 39 (46%) existed only as natural-language prompt instructions.
* Among 23 requirements passed from Root to Workers, 19 lacked executable checks.

**2. Fault-injection experiments**

* Replayed 19 injected faults across 29 runs.
* The existing FBS implementation blocked all 10 plan and delivery faults.
* Six additional faults passed the existing 125-case test suite (2,599 assertions) and were accepted.
* Six additional Host-level checks caught five of those six previously undetected faults, with no false positives.

**3. Controlled requirement-relay study**

* Conducted approximately 1,150 model calls, using cached results for reproducibility.
* A supervisor relying on compressed notes approved 71% of deliberately flawed plans.
* A programmatically checked requirement ledger preserved formalized requirements across handoffs at approximately one-sixth of the input-token cost.
* Requirements omitted from the ledger remained outside its protection.

### Main contribution

Our results demonstrate both the practical value and the limitations of executable oversight in multi-agent systems.

Programmatic constraints can enforce formalized requirements more consistently than relying exclusively on natural-language supervision. However, requirements that are never formalized or incorporated into executable checks can still be missed.

This is not a claim of complete safety or universal reliability. It is an experimentally grounded investigation of the boundary between natural-language supervision and executable control.

### Open research artifacts

* **Preprint (Zenodo, v8):** [Formalize or Lose It: What Executable Constraints Control in an Agent Swarm | Zenodo](https://zenodo.org/records/24292369)
* **Code, datasets and reproducibility materials:** [GitHub - nimayshah123/dar-executable-constraints: Code, data and results for Formalize or Lose It: what executable constraints control in an agent swarm (Apart Research Swarm Alignment Hackathon, November 2026) · GitHub](https://github.com/nimayshah123/dar-executable-constraints)
* **FBS implementation:** [GitHub - zionlinne/feasibility-scheduler: Feasibility Scheduler clean-room package · GitHub](https://github.com/zionlinne/feasibility-scheduler)

We welcome independent replication, technical criticism, and discussion with researchers working on multi-agent systems, agent reliability, and AI safety.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/research-release-formalize-or-lose-it-experimental-results-on-executable-oversight-in-agent-swarms/192381)
