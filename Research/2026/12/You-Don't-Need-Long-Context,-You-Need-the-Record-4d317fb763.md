---
title: "You Don't Need Long Context, You Need the Record"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39334"
tags: ["CtrlB Recall", "上下文压缩", "长程Agent"]
---

# You Don't Need Long Context, You Need the Record

测量压缩后上下文丢失的智能体历史信息，提出可检索记录方案提升回忆准确率。

[阅读原文](https://arxiv.org/abs/2611.39334)

## 内容

arXiv:2611.39334v1 Announce Type: new
Abstract: Frequent compaction keeps long-horizon agents accurate on task benchmarks while their context stays short (arXiv:2611.05306). We measure what that short context loses about the agent's own past. At real compaction points in four engineers' coding-agent sessions, the post-compaction context contained 6% exact answers and 40% gist answers. Agents with only that context scored 22-35% on questions about earlier work. On 50 questions, a baseline given the history since the previous compaction scored 56%, versus 90% with search. With the full record in CtrlB Recall and a one-line instruction to search it, four models in two families scored 81-94%. Plain transcript files searched with grep scored 77-94% and were lower on gist questions in three of the four models. In a synthetic scale test at 100 times the record, the grep calls that completed took minutes, whereas CtrlB stayed near 1 second. Without the instruction, agents often did not search. CtrlB Recall also answered questions about the team's earlier sessions that no summary addressed. With a searchable record, compaction can be lighter: removing the summary preserved observed recall in the tested configurations, at lower cost.
