---
title: "Cassette-Editor: An Agent Harness for Editing Video the Way You Do"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.37690"
tags: ["Cassette-Editor", "视频编辑Agent", "89%通过率"]
---

# Cassette-Editor: An Agent Harness for Editing Video the Way You Do

提出视频编辑Agent框架Cassette-Editor，用类型化补丁加规则校验，31个编辑请求通过率89%，成本低于一半。

[阅读原文](https://arxiv.org/abs/2610.37690)

## 内容

arXiv:2610.37690v3 Announce Type: replace-cross
Abstract: Coding agents work in an environment built for them: a compiler or a test checks each change and points to the fault, and version control keeps every change in a project people can continue. Video editing agents lack one: an edit's correctness shows only in the costly rendered video, which does not point to the decision at fault, and existing systems offer either editing operations that cover only anticipated edits or a script whose output is a video the user cannot keep editing. We present Cassette-Editor, a complete agent harness for video editing that lets the agent edit the way a person does: knowing what the project allows, seeing what each change affects, and revising from there. The agent writes patches of typed changes to the editor's timeline document. A schema check and a rulebook shared with manual editing check each patch before it commits; a rejected patch leaves the project unchanged and returns each problem located with repair options, and an accepted one becomes a step of the history the user also edits. Reads map source analysis to the frames of the current edit. Because manual gestures are writes in the same language, folded by the same executor and rulebook, the agent can express every change a manual edit makes to the project. On 31 editing requests with the model held fixed, the complete harness passed 89% of trials against 47% for the same model with ten basic editing operations and without the rulebook, at less than half the agent time and cost per successful request; the loss fell on requests at rule boundaries, composite edits, and undo, not on finding content.
