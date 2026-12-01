---
title: "Integrating High-Level Requirements to Low-Level Tests with Machine-Readable V&V Specifications"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.17686"
tags: ["VNVSpec", "V&V规范", "可追溯性"]
---

# Integrating High-Level Requirements to Low-Level Tests with Machine-Readable V&V Specifications

开源框架VNVSpec把验证与确认规范表示为机器可读数据，将高层需求经追溯图关联到测试结果并生成判定报告。

[阅读原文](https://arxiv.org/abs/2607.17686)

## 内容

arXiv:2607.17686v2 Announce Type: replace-cross
Abstract: Software teams have mature tools for low-level testing, such as pytest, JUnit, and Jest, while systems engineering provides rigorous principles for design verification and validation (V&V). In practice, however, these two traditions are rarely integrated, and the link between users' high-level requirements and the low-level tests that machines execute is maintained manually, if at all. This gap is consequential for AI-enabled and cyber-physical systems: regulation and safety standards now require traceable evidence that high-level requirements are met. We introduce VNVSpec, an open-source framework that represents V&V specifications as typed, machine-readable data and assesses them against collected evidence. Requirements can be specified directly or imported from catalogs derived from published standards and framework documentation. The framework checks the wording of requirements, links decomposed requirements to test results through a traceability graph, and compiles the evidence into verdicts and role-specific reports. We evaluate the framework in two ways: by applying it to its own 36-requirement specification and by benchmarking it on synthetic specifications of up to 10,000 requirements. At this largest size, every core operation except YAML serialization and loading completes in under 0.4 s. Finally, we outline what would be required to apply the framework to robotic and cyber-physical systems. The framework, its test suite, and the catalogs are available at https://github.com/ai-vnv/vnvspec.
