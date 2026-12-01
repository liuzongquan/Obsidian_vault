---
title: "Naming places makes AI models fabricate disaster damage"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38014"
tags: ["MLLM", "灾害评估", "地名偏差"]
---

# Naming places makes AI models fabricate disaster damage

在27个多模态大模型中，仅告知影像地名就使灾害误报增至五倍，真实损毁检出提升18个百分点。

[阅读原文](https://arxiv.org/abs/2611.38014)

## 内容

arXiv:2611.38014v1 Announce Type: cross
Abstract: Multimodal large language models (MLLMs) are increasingly developed to support satellite-based disaster response, allowing responders to query imagery in natural language for rapid damage assessment and triage. Operational requests routinely specify where an image was taken to provide local context, such as topography or building practices. However, such context may also activate what models have learned about previous disasters at the same place. Here we show across 27 MLLMs that merely naming the place shown in an image alters damage reports. Relative to unassociated control places, disaster-linked places increase false alarms fivefold and raise real-damage detection by 18 percentage points. The false-alarm increase over no cue triples with bi-temporal input and grows further when the event date ties the cue to a specific disaster. The effect extends to simulated response decisions, grows with independently measured disaster knowledge, and internally shifts the answer towards damage while leaving image representations intact. Even without a cue, models infer locations and report more damage when assigning scenes to conflict-affected countries. Common safeguards cannot remove the effect completely, and they either cause under-reporting or leave more cases unanswered. Left unchecked, as MLLMs enter emergency workflows, this knowledge-driven bias risks diverting scarce rescue teams and relief supplies towards intact areas with prominent disaster histories and away from real damage elsewhere, amplifying existing inequities in who receives aid.
