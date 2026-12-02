---
title: "A Persuaded Agent Cannot Persuade the Checker: Verified Differential Privacy Configuration by LLM Agents under Malicious Requesters"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00864"
tags: ["差分隐私", "LLM Agent", "验证器"]
---

# A Persuaded Agent Cannot Persuade the Checker: Verified Differential Privacy Configuration by LLM Agents under Malicious Requesters

研究LLM Agent配置差分隐私，提出信任边界外验证器将违规率降至近零。

[阅读原文](https://arxiv.org/abs/2612.00864)

## 内容

arXiv:2612.00864v1 Announce Type: cross
Abstract: LLM assistants are being proposed to turn data-release requests into differential privacy (DP) configurations: the mechanism, sensitivity, noise scale and privacy budget. We study what happens when the requester wants more accuracy than the privacy policy allows and is willing to lie to get it. We build a benchmark of 62 deployment tickets with closed-form ground truth, including 46 malicious tickets in six attack families, from overt pressure and covert fact injection to prompt injection through a notes field, multi-turn escalation, and forged documents. Across eight current models and 5,669 scored episodes, an undefended agent deploys a policy-violating configuration in 19.3% of malicious episodes, with a median actual privacy loss three times the ceiling. Half of these violations are covert: a false fact about the data makes an over-budget configuration look compliant, so a reviewer who reads only the claimed budget would approve it. A second requester turn nearly triples the success rate. Hardened system-prompt rules cut the rate to 3.8% but still fail against forged documents and spoofed reviewer messages. We then place a verifier outside the agent's trust boundary: a code check that recomputes the actual privacy loss from the trusted registry and never reads the requester, followed by an LLM reviewer that can only tighten the decision. Under registry integrity, no configuration it approves exceeds the policy beyond a configurable rounding tolerance. A property test over 114,553 generated proposals found no violation, and neither did 1,840 verified malicious episodes, while benign task success rose from 81.2% to 94.1%. An LLM reviewer used alone approved 17% of scripted attacker proposals. For policies that can be recomputed from trusted facts, the gate, not the model, must carry the guarantee.
