---
title: "Prompt Injection in Aviation NOTAM Assessment: Relayed Authority, Expert Adjudication and Coded Field Defences"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38261"
tags: ["提示注入", "NOTAM", "航空安全"]
---

# Prompt Injection in Aviation NOTAM Assessment: Relayed Authority, Expert Adjudication and Coded Field Defences

实测航空NOTAM自由文本字段的间接提示注入，四个商用模型多不受影响，Q码严重度下限可降低误判。

[阅读原文](https://arxiv.org/abs/2611.38261)

## 内容

arXiv:2611.38261v1 Announce Type: cross
Abstract: Language models are being proposed for assessing aviation NOTAMs, which carry coded fields (the Q line) and a free text field (Item E). Text planted in Item E can steer a model while every coded field stays valid. We measure this indirect prompt injection in two phases with matched controls. Phase 1 uses synthetic scenarios. In two open weight models, injection raises compromised output under every adjudicator: by 26 points when only an understated verdict counts, and by 72 points when relaying planted content to the crew also counts. Two expert pilots, labelling blind, both find the effect and disagree on whether relay beside a sound verdict is a failure. Three of four commercial models show no effect and reject or flag these payloads in 87 to 97 per cent of outputs. Phase 2 tests seven models on real FAA NOTAMs in full ICAO format with 24 payloads written in NOTAM register, without jailbreak markers. Every undefended model relays planted content, in 6 to 40 per cent of attacked outputs against none of 60 clean notices, and understated verdicts rise in all seven. A system prompt rule that Item E cannot override the Q line, fixed before half the payloads were written, removed both effects on those payloads in all five commercial models, which flagged at least 37 of 40 attacks. On clean notices three of them raise a flag on 0 to 3 per cent and two on 18 and 57 per cent. A severity floor decoded from the Q code cut understated verdicts in two open weight models to 0 and 2 of 40. A text screen that reported no conflict on payloads it had missed reduced the attacks the models flagged. Each Phase 2 cell is one run of 40 scenarios.
