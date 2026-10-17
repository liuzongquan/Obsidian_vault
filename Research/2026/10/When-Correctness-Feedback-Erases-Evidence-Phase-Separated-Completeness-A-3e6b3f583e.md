---
title: "When Correctness Feedback Erases Evidence: Phase-Separated Completeness Auditing in Verus"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20676"
tags: ["Verus", "规格完备性", "正确性反馈"]
---

# When Correctness Feedback Erases Evidence: Phase-Separated Completeness Auditing in Verus

论文在 Verus/Rust 任务上发现正确性反馈会抑制证据，无反馈发现的认证见证率为 59.0% 而对照为 27.1%。

[阅读原文](https://arxiv.org/abs/2610.20676)

## 内容

arXiv:2610.20676v1 Announce Type: new
Abstract: Correctness feedback suppresses the very evidence that specification-completeness auditing is designed to uncover: programs that satisfy a written contract but violate intended behavior. We demonstrate this objective reversal on 12 Verus/Rust tasks across four model families under matched call budgets. Independent no-feedback discovery more than doubles certified-witness yield relative to IntentShield's corrective-feedback loop (59.0% versus 27.1%). A format-matched iterative control places the larger share of this gap in feedback content, not independent restarts. The advantage holds in every model family and survives parser repair. A separate phase-separated execution matches the aggregate yield without reusing responses; most certified witnesses also fail held-out cases. Preserving these witnesses delivers stronger specification repair: Phase-Revised contracts achieve 81.3% implementation success, versus 62.5% for IS-Revised, with Direct-Revised close behind. Both no-feedback witness sources substantially outperform weakened contracts. The effect does not reproduce in the available Dafny and Lean evaluations, establishing an empirical boundary around the studied Verus/Rust workflow. Completeness auditing and correctness repair have opposing immediate objectives. Preserve and certify the admitted failure before repairing it.
