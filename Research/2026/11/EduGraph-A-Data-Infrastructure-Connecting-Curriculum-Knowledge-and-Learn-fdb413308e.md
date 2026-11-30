---
title: "EduGraph: A Data Infrastructure Connecting Curriculum Knowledge and Learner Evidence for Teaching Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37200"
tags: ["EduGraph", "教育知识图谱", "教学智能体"]
---

# EduGraph: A Data Infrastructure Connecting Curriculum Knowledge and Learner Evidence for Teaching Agents

构建以课程标准为锚的EduGraph数据基础设施，覆盖K-12共5269个概念与4882条先修关系，并记录学习者证据供教学智能体调用。

[阅读原文](https://arxiv.org/abs/2611.37200)

## 内容

arXiv:2611.37200v1 Announce Type: new
Abstract: Teaching agents need to connect curriculum expectations with evidence of individual learning. However, curriculum standards, textbook catalogs, and learner observations are organized around different knowledge units, making their relationships difficult to establish and maintain. We present EduGraph, a data infrastructure that uses curriculum standards as the central anchor to construct a shared and versioned concept space, onto which 527 textbook volumes from 18 publishers and editions are mapped as publisher-specific views. The knowledge space spans the K-12 education system, covering 5,269 teachable concepts from primary, junior, and senior education across ten subjects. It further organizes 4,882 prerequisite relations among concepts to represent structured learning paths across educational stages. Building on this unified foundation, EduGraph grounds each learning observation in two distinct roles: the concept targeted by the question and, when the evidence supports one, the learner issue it exposes. These groundings are recorded as append-only evidence and projected into a replayable learner state. An agent-facing interface exposes curriculum knowledge and learner state to teaching agents. Through resource audits, grounding evaluations, and teaching-decision assessments, we demonstrate how EduGraph provides a reusable data foundation that agents can directly consume or integrate with existing memory.
