---
title: "Cassette-Editor: An Agent Harness for Editing Video the Way You Do"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.37690"
tags: ["Cassette-Editor", "视频编辑Agent", "时间线编辑"]
---

# Cassette-Editor: An Agent Harness for Editing Video the Way You Do

Cassette-Editor把时间线文档作为Agent动作语言，用模式校验与补丁提交管理视频编辑，案例中优于Codex CLI。

[阅读原文](https://arxiv.org/abs/2610.37690)

## 内容

arXiv:2610.37690v2 Announce Type: replace-cross
Abstract: Coding agents work in an environment built for them: they read and edit a project, a compiler or a test checks each change automatically and points to the fault, and version control keeps every change in a project that people can review, revert, and continue. Video editing agents lack such an environment; whether an edit is correct shows only in the rendered video, which is costly to inspect and does not point to the decision at fault. Existing systems give the agent either a set of editing operations, which covers only anticipated edits, or a script whose output is a video the user cannot keep editing. We present Cassette-Editor, a complete agent harness for video editing that lets the agent edit the way a person does: knowing what the project allows, seeing what each change affects, and revising from there. It makes the timeline document the agent's action language, in which edits are compositions of typed changes rather than separate tools. A schema check and a rulebook shared with manual editing define what the project allows. An accepted patch commits as one step of the history the user also edits; a rejected one leaves the project unchanged, with each problem located and repair options listed for the next attempt. Reads map source analysis to the frames of the current edit, so the agent can tell what the edit now shows. A parity evaluation shows that every manual action the editor registers, on its test fixtures, can be expressed as an agent patch that reaches the same independently specified document. In a preliminary case study of consecutive revisions to a long documentary rough cut, Cassette-Editor completed more of the judged requests than Codex CLI, which worked from media files without the project, with the same model at similar cost; with a stronger model, under which both completed every request, it used fewer tokens and less time per delivery.
