---
title: "Qodana 2026.3 Release: What’s New"
source: "The JetBrains Blog"
category: "人工智能"
score: 66
published: "2026-11-25T20:02:33+08:00"
link: "https://blog.jetbrains.com/qodana/2026/11/qodana-2026-3-release/"
tags: ["Qodana 2026.3", "Dart", "基线匹配"]
---

# Qodana 2026.3 Release: What’s New

JetBrains发布Qodana 2026.3，新增Dart/Flutter代码分析，基线匹配精度由45%提升至90%。

[阅读原文](https://blog.jetbrains.com/qodana/2026/11/qodana-2026-3-release/)

## 内容

Qodana 2026.3 release brings Dart and Flutter projects into Qodana, so you can review code analysis findings together with your team. Baseline matching is now more accurate: In targeted validation across four scenarios, average precision rose from 45% to 90%. Qodana is better at recognizing an existing issue after a file move, rename, or refactoring, helping quality gates stay focused on new problems.

There’s more to explore on the security side. New .NET checks help you find cryptographic algorithms and SSL protocols that need a closer look as you plan for post-quantum security. Qodana can now follow untrusted input through Spring applications, while improved inspections for JavaScript, TypeScript, and C# produce fewer false alarms.

[Try Qodana](https://jb.gg/uxm4jo "Try Qodana")

## Table of Contents

* [Dart and Flutter code analysis](https://blog.jetbrains.com/qodana/2026/11/qodana-2026-3-release/#dart-and-flutter-code-analysis)
* [A new baseline algorithm for more accurate issue matching](https://blog.jetbrains.com/qodana/2026/11/qodana-2026-3-release/#a-new-baseline-algorithm-for-more-accurate-issue-matching)
* [Deeper security analysis](https://blog.jetbrains.com/qodana/2026/11/qodana-2026-3-release/#deeper-security-analysis)
  + [Post-quantum cryptography inspections for .NET](https://blog.jetbrains.com/qodana/2026/11/qodana-2026-3-release/#post-quantum-cryptography-inspections-for-net)
  + [Spring-aware taint analysis](https://blog.jetbrains.com/qodana/2026/11/qodana-2026-3-release/#spring-aware-taint-analysis)
  + [OpenGrep taint analysis without a trace limit](https://blog.jetbrains.com/qodana/2026/11/qodana-2026-3-release/#open-grep-taint-analysis-without-a-trace-limit)
  + [More precise security inspections for JavaScript, TypeScript, and C#](https://blog.jetbrains.com/qodana/2026/11/qodana-2026-3-release/#more-precise-security-inspections-for-java-script-type-script-and-c)
  + [What to do next](https://blog.jetbrains.com/qodana/2026/11/qodana-2026-3-release/#what-to-do-next)

## Dart and Flutter code analysis

Building a Dart or Flutter app? You can now analyze it with Qodana. When the Dart analyzer flags a problem, the Qodana report shows the affected code and explains what happened. Your team can review those findings together, decide what to address, and see what changes over time.

In the first illustrative example, Qodana reports a `dead_code_on_catch_subtype` diagnostic in `backup_restorer.dart`. A general `IOException` handler comes before a `FileSystemException` handler, so the more specific handler can never run. The report highlights the unreachable block and explains why it will be skipped.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/image-65.png)

The second example shows an `unreachable_switch_case` diagnostic in `job_queue.dart`. Earlier patterns already cover the `restore` case, so that branch will never execute. Qodana points to the affected case and shows the analyzer’s explanation in the report.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/image-66.png)

[Run Qodana 2026.3](https://jb.gg/bcgoes) on a Dart or Flutter project to see these diagnostics alongside your code and review the findings with your team.

## A new baseline algorithm for more accurate issue matching

A file move, rename, or refactoring can make an old finding look like a new one. Qodana 2026.3 is better at recognizing when a given finding has come up before, so your quality gate can focus solely on issues that arose during the latest development cycle. An extended hash cascade and an improved matching algorithm make this possible. The improvement is currently available for Java, Kotlin, JavaScript, and TypeScript, with more languages to follow.

We tested this on findings that are easy to misclassify after code changes. The tables show how often Qodana recognizes an existing finding or identifies a new one. They measure baseline matching, not whether an inspection catches a defect. All differences are shown in percentage points.

Java and Kotlin: 889 findings from five months of incremental analysis of the Ultimate monorepo (January – May 2026), limited to changed files.

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **State** | **Metric** | **Old** | **New** | **Δ (pp)** |
| Unchanged | Precision | 52.49% | 95.30% | **+42.81** |
| Unchanged | Recall | 28.96% | 91.61% | **+62.65** |
| Unchanged | F1 | 37.33% | 93.42% | **+56.09** |
| New | Precision | 77.18% | 96.55% | **+19.37** |
| New | Recall | 96.72% | 97.67% | **+0.95** |
| New | F1 | 85.85% | 97.10% | **+11.25** |

JavaScript and TypeScript: 359 findings from four months of analysis of the open-source Next.js repository (May – August 2026).

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **State** | **Metric** | **Old** | **New** | **Δ (pp)** |
| Unchanged | Precision | 16.67% | 86.65% | **+69.98** |
| Unchanged | Recall | 2.25% | 80.63% | **+78.38** |
| Unchanged | F1 | 3.97% | 83.06% | **+79.09** |
| New | Precision | 33.40% | 82.61% | **+49.21** |
| New | Recall | 94.19% | 88.37% | **−5.82** |
| New | F1 | 48.41% | 85.39% | **+36.98** |

The biggest improvement is in recognizing findings that have come up in previous analyses, even when the surrounding code has changed. Matching of new findings improved overall, too. The tables also show a trade-off: for JavaScript and TypeScript, recall for new findings is lower, even though precision and F1 have improved.

The code examples show why matching is difficult. The original finding is attached to a condition that is always true. The following changes move or rename the file and refactor the surrounding code, while the underlying problem remains.

Original code, where the condition is always true:

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/image-7.jpeg)

After a file move and a small refactoring:

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/image-67.png)

After a file rename:

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/image-8.jpeg)

After a larger refactoring that moves the condition into another method:

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/image-68.png)

On your first Qodana 2026.3 run with an existing baseline, review how findings are classified after file moves or refactorings and check the quality gate result. This is especially useful for teams whose CI pipelines depend on the distinction between new and existing problems.

## Deeper security analysis

In the last release, we introduced [post-quantum checks for JVM projects](https://blog.jetbrains.com/qodana/2026/07/qodana-2026-2-more-security-better-coverage-less-configuration/) and made the SABER benchmarks public. Now those checks are also available for .NET projects, Spring analysis can follow untrusted input through Java applications, and existing security inspections produce fewer false alarms.

### Post-quantum cryptography inspections for .NET

Before you can plan a move to post-quantum security, you need to know which algorithms and protocols your .NET code uses. Qodana 2026.3 helps you find them. Its new inspections flag algorithms that are not post-quantum compatible and detect pre-quantum SSL protocols. They also show the algorithms used in your code and their [NIST security ratings](https://csrc.nist.gov/pubs/ir/8547/final).

The example below shows a finding next to the affected .NET code, with an explanation you can use to review it.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/image-69.png)

To try it, analyze a .NET project with Qodana 2026.3 and review the security findings for algorithm and SSL protocol usage.

### Spring-aware taint analysis

A value can enter a Spring application through an HTTP request and travel through the code before reaching a SQL query. Qodana 2026.3 can now follow that path. It recognizes annotations such as `@RequestParam` as sources of untrusted input and reports paths that could lead to a security issue. The example below shows one such path flagged as a potential SQL injection.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/image-70.png)

What can a PDF conversion endpoint reveal about AI-generated code? In our companion case study, Qodana follows a JSON request value from Spring’s `@RequestBody` through `DocumentController` and `DocumentService` to a `ProcessBuilder` shell command. Read the [full case study](https://blog.jetbrains.com/qodana/2026/11/ai-generated-code-security-risks/) to see the trace, why the path matters, and how the conversion could be made safer.

### OpenGrep taint analysis without a trace limit

To identify risky data flows, taint analysis follows a trace: one possible route from untrusted input to a sensitive operation. Branches and function calls can create many such routes through an application. Previously, Qodana’s OpenGrep-powered inspection had a default limit of 100 traces. The limit helped keep analysis time under control, but once it was reached, any additional paths went unchecked.

In Qodana 2026.3, we reduced the time needed to process each trace and removed the limit. Qodana can now examine more paths while keeping overall analysis time roughly comparable. For developers and security teams, this means broader coverage of complex data flows and fewer paths left unchecked because of a fixed threshold.

### More precise security inspections for JavaScript, TypeScript, and C#

We ran the same [SABER benchmark](https://jb.gg/zem9jw) projects against both releases to see how the updated JavaScript, TypeScript, and C# inspections performed. The comparison below shows more known benchmark issues found and fewer false alarms.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/Screenshot-2026-11-24-at-15.01.32.png)

This leaves security teams with fewer alerts to sort through. Results vary by benchmark, and SABER does not report TypeScript separately.  
  
Explore the [full benchmark](https://jb.gg/zem9jw) for project-level results and individual reports.

### What to do next

Already using Qodana? These features are available now. On your next run, see how the baseline handles findings after a move or refactoring, and explore the new checks that apply to your project.

New to Qodana? See the analysis workflow in a demo and find out which of these checks would be useful for your team.

[Book a demo](https://jb.gg/dxsovq "Book a demo")

Get more practical insights on code quality and security. [Subscribe to the Qodana blog](https://jb.gg/15rbgr) for new posts.
