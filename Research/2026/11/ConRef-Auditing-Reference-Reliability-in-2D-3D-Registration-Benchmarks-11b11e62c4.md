---
title: "ConRef: Auditing Reference Reliability in 2D/3D Registration Benchmarks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26758"
tags: ["2D/3D配准", "基准审计", "参考位姿"]
---

# ConRef: Auditing Reference Reliability in 2D/3D Registration Benchmarks

提出多视图ConRef框架审计配准基准参考位姿，Femur数据集上与原参考差异达2.06mm。

[阅读原文](https://arxiv.org/abs/2611.26758)

## 内容

arXiv:2611.26758v1 Announce Type: new
Abstract: Purpose: Accurate 2D/3D registration is crucial for image-guided orthopedic interventions, enabling the alignment of preoperative 3D anatomy with intraoperative X-ray observations for surgical navigation. Public benchmarks have facilitated the development and evaluation of increasingly accurate registration methods. However, as registration errors approach the uncertainty of benchmark reference poses, measured performance may be limited by reference inaccuracies rather than algorithmic errors alone. Methods: We propose Consensus Reference (ConRef), a multi-view framework for auditing reference poses in existing X-ray/computed tomography (CT) registration benchmarks. By jointly exploiting multiple X-ray observations, ConRef estimates an additional reference pose, quantifies its uncertainty, and identifies potential X-ray outliers. We validate the framework using independent anatomical evidence and a newly acquired X-ray/cone-beam CT (CBCT) phantom dataset with bead-based reference poses. Results: On our BeadPhant dataset, ConRef differed from independent bead-based references by 0.08-0.12 mm, while discrepancies with original references reached 2.06 mm on the Femur dataset. It also flagged 22 DeepFluoro X-rays as potential outliers. On Femur F5, reference choice changed the submillimeter success conclusions of the same registrations. Conclusion: Our findings demonstrate that reference discrepancies can influence the evaluation of high-accuracy 2D/3D registration methods. By providing an additional, independently validated reference and identifying potential inconsistencies, ConRef enables systematic auditing of existing benchmarks and supports more reliable evaluation of registration error.
