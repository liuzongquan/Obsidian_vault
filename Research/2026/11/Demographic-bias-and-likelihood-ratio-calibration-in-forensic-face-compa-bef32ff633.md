---
title: "Demographic bias and likelihood-ratio calibration in forensic face comparison, measured with synthetic faces and checked against real ones"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37694"
tags: ["人脸比对", "族群偏差", "似然比校准"]
---

# Demographic bias and likelihood-ratio calibration in forensic face comparison, measured with synthetic faces and checked against real ones

用合成人脸测评法证人脸比对的族群偏差与似然比校准，并在真实人脸数据上验证方向。

[阅读原文](https://arxiv.org/abs/2611.37694)

## 内容

arXiv:2611.37694v1 Announce Type: new
Abstract: Face recognition scores in forensic casework are increasingly reported as likelihood ratios (LRs). Whether these are equally well calibrated for every demographic group is hard to test, for lack of casework-like data with known identities. I generated 4,991 synthetic persons, balanced over 18 ancestry groups, gender and age, and rendered them as passport photos, edited scenes, degraded CCTV stills and simulated video (689,484 comparisons). A commercial system used in forensic practice and seven open-source recognisers were tested, with LRs calibrated by logistic regression with ELUB bounds, globally and per group. Results were checked on real faces (FairFace, BFW, RFW, SCface) and with a second image generator. On passport photos the groups hardly differed. On CCTV and video all systems ranked the groups in the same way: South and Southeast Asian and Afro-Caribbean faces had two to three times the average false match rate, European faces almost none. One global calibration therefore overstated the LR for the first groups and understated it for European faces, about fivefold between the extremes. Newer recognisers were more accurate, but not fairer. Real faces with identities showed the same direction, with a similar size on BFW and a smaller one on the cleaner RFW images, and a second generator halved the effect. Label-free cohort normalisation reduced but did not remove the differences. Synthetic faces show the direction of demographic bias and are useful for testing mitigation, but do not give its exact size; validation per group and image condition on real material remains necessary.
