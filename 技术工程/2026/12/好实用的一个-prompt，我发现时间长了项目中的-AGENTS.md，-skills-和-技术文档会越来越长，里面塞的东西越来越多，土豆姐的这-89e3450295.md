---
title: "好实用的一个 prompt，我发现时间长了项目中的 AGENTS.md， skills 和 技术文档会越来越长，里面塞的东西越来越多，土豆姐的这个 prompt 本质上是把这些内容审计并尽可能精简甚至..."
source: "Viking(@vikingmute)"
category: "技术工程"
score: 69
published: "2026-12-04T15:17:32+08:00"
link: "https://x.com/vikingmute/status/2128750533855043964"
tags: ["AGENTS.md", "上下文精简", "Ablation评测"]
---

# 好实用的一个 prompt，我发现时间长了项目中的 AGENTS.md， skills 和 技术文档会越来越长，里面塞的东西越来越多，土豆姐的这个 prompt 本质上是把这些内容审计并尽可能精简甚至...

博主分享一份prompt：审计仓库中面向Agent的规则文本，能机器化的转成代码，并用对照实验验证必要性。

[阅读原文](https://x.com/vikingmute/status/2128750533855043964)

## 内容

好实用的一个 prompt，我发现时间长了项目中的 AGENTS.md， skills 和 技术文档会越来越长，里面塞的东西越来越多，土豆姐的这个 prompt 本质上是把这些内容审计并尽可能精简甚至删除仓库里所有面向agent的规则文本。  
然后把能机器化的部分全部转成代码 类型 lint以及测试等等，而且最后一步测试删除以后跑真实测试看是否真的有影响，用这样的过程精简了规则文本又可以减少上下文。  
  
大家如果老项目这些文件越来越冗长就可以来试试看。

![lauren](https://pbs.twimg.com/profile_images/2093473719830315008/oo09g1Ov_normal.jpg)

lauren@poteto

here's a prompt you can try  
  
Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window.  
  
1. Inventory: list every doc, rule, and skill file, its byte size, and classify each claim into:  
 - Restates code or types (delete)  
 - Mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose)  
 - Irreducible judgment call (candidate to keep, only if concise)  
  
2. Prune and enforce: move enforceable rules into CI/lints/tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.  
  
3. Run a blinded ablation eval before keeping any remaining instructions/skills:  
 - Pick 1 to 2 representative real tasks from this repo with an objective rubric and stress tests.  
 - Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least 2 points).  
 - Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in the text under test:  
 - A: full current instructions/skills  
 - B: domain-only instructions  
 - C: minimal root instructions only (0 skills/extra docs)  
 - Audit transcripts for leaks (verify which files were actually opened vs just sitting in the system prompt).  
 - Grade blinded diffs + built artifacts only (strip branch names, SHAs, and notes) using a separate judge model + automated probe tests.  
  
4. Report the scorecard, which docs/skills were never opened, where extra text hurt or helped, and delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into tests or lints, not new prose.

[🔗 View Quoted Tweet](https://x.com/poteto/status/2128595523787431957)

💬5🔄0❤️8👀1263📊7
