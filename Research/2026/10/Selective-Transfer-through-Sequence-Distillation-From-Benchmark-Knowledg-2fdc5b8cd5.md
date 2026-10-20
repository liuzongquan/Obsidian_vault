---
title: "Selective Transfer through Sequence Distillation: From Benchmark Knowledge to Backdoor Behaviour"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26311"
tags: ["知识蒸馏", "后门迁移", "序列蒸馏"]
---

# Selective Transfer through Sequence Distillation: From Benchmark Knowledge to Backdoor Behaviour

发现蒸馏对教师属性具选择性：基准知识经四种通道均可传递，拒绝后门仅随logit蒸馏迁移。

[阅读原文](https://arxiv.org/abs/2610.26311)

## 内容

arXiv:2610.26311v1 Announce Type: new
Abstract: Knowledge distillation is widely used to transfer capabilities from teacher models to student models, but recent work shows that it can also transfer unintended teacher properties. We study whether different hidden teacher properties survive the same distillation channels. Specifically, we compare two properties: benchmark-associated knowledge and refusal backdoors, and show that distillation treats them very differently. Teachers fine-tuned on benchmark data successfully pass that knowledge to students through all four distillation channels we test, including when students are trained only on teacher-generated number sequences containing no natural language or domain content whatsoever. Refusal backdoors tell the opposite story: backdoored teachers achieve near-perfect triggered refusal, yet sequence-distilled students inherit essentially none of this behaviour. Logit-based distillation transfers it substantially, reaching up to 85.5\% triggered refusal in students that saw zero backdoor examples. Distillation is therefore selective, and the selection criterion is not what data the student sees, but what structure the teacher's property has. The code is available at https://github.com/MJonibek/kd-leakage.
