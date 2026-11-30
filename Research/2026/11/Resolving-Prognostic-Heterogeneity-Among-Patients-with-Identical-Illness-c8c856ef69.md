---
title: "Resolving Prognostic Heterogeneity Among Patients with Identical Illness Severity Scores in Sepsis: A Three-Site Retrospective Study"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.27421"
tags: ["脓毒症", "SOFA-2", "风险分层"]
---

# Resolving Prognostic Heterogeneity Among Patients with Identical Illness Severity Scores in Sepsis: A Three-Site Retrospective Study

基于三站点46626名脓毒症患者构建小时级死亡风险指数，同SOFA-2分层下的配对AUROC达0.71至0.79，优于SOFA-2加年龄等基线。

[阅读原文](https://arxiv.org/abs/2608.27421)

## 内容

arXiv:2608.27421v2 Announce Type: replace
Abstract: Sepsis patients with the same Sequential Organ Failure Assessment-2 (SOFA-2) score can have very different risks of death, yet many medical use cases often treat them as equivalent. We tested whether an hourly index built from routinely charted electronic health record data can separate these patients by risk. In a retrospective study of 46,626 adults meeting Sepsis-3 criteria at three US health systems, we developed the index on MIMIC-IV by averaging 20 neural networks that predicted in-hospital death or hospice discharge from 43 routinely charted variables. We then applied it unchanged to held-out MIMIC-IV patients and to Emory Healthcare and University of Pittsburgh Medical Center. We measured tied-pair AUROC: the probability that, of two patients with the same SOFA-2 score, the one who died or went to hospice was rated higher risk (0.5 is chance). At 24 hours after ICU admission, our index reached 0.71-0.79, versus at most 0.65 for SOFA-2 plus age, APACHE II, lactate, or change in SOFA-2. In a simulated trial requiring SOFA-2 of at least 6, enrolling half of eligible patients by our index needed 27% (95% CI 21%-32%) fewer patients per arm than screening by SOFA-2 alone. In a simulated crisis triage protocol with critical care for about 80% of patients, using our index instead of SOFA-2 denied critical care to 15.5 (95% CI 13.1-17.9) fewer eventual survivors per 1,000. Routinely charted data can separate patients with the same SOFA-2 score by risk better than existing tools. Used alongside SOFA-2, such an index could make sepsis trials smaller and help triage protocols direct critical care toward likely survivors, pending prospective validation.
