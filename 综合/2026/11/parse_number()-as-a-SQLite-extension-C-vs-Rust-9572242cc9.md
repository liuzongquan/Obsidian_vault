---
title: "parse_number() as a SQLite extension: C vs Rust"
source: "Simon Willison's Weblog"
category: "综合"
score: 72
published: "2026-11-09T06:26:00+08:00"
link: "https://simonwillison.net/2026/Nov/8/sqlite-parse-number-c-vs-rust/"
tags: ["SQLite扩展", "C vs Rust", "parse_number"]
---

# parse_number() as a SQLite extension: C vs Rust

用Claude辅助对比C与Rust实现SQLite parse_number函数的体积与逐行解析性能。

[阅读原文](https://simonwillison.net/2026/Nov/8/sqlite-parse-number-c-vs-rust/)

## 内容

**Research:** [parse\_number() as a SQLite extension: C vs Rust](https://github.com/simonw/research/tree/main/sqlite-parse-number-c-vs-rust#readme)

I was out walking the dog when I got curious about how easy/difficult it would be to write a SQLite C extension that adds a `parse_number()` function for turning strings like `-$1,234.56` or `'12.5%'` into numeric values that could be summed and sorted.

I fired up regular Claude chat (Opus 5.5) [and prompted](https://claude.ai/share/7f18f157-6c96-4d49-a1d4-f02403e3b261):

> `I'm thinking about a SQLite custom function 'parse_number(value)' that strips ',', '$', '£' and '%', handles a leading '-', and returns 'NULL' for anything it can’t parse`
>
> `Explore the difference between building this as a SQLite extension in C v.s. in Rust - I want to compare performance and code complexity and size of the resulting`.so`(or whatever) file`

This gave me a solid starting point - the Rust extension was 321 KB (using [Rusqlite](https://github.com/rusqlite/rusqlite)) and 298 KB (using [sqlite-loadable-rs](https://github.com/asg017/sqlite-loadable-rs)), while the C extension was 14 KB. But the Rust extension was faster!

Turns out that's because the Rust equivalent of C's `strtod` is "twice as fast". So I prompted:

> `Try writing your own C function for parsing text into a decimal number that catches up to or beats the Rust implementation`

And it did:

> Net cost per row over 2 million rows, lower is better:
>
> |  | first C | new C | rusqlite | sqlite-loadable |
> | --- | --- | --- | --- | --- |
> | Mixed data | 67 ns | **19 ns** | 46 ns | 41 ns |
> | Integers only | 25 ns | **16 ns** | 36 ns | 32 ns |
> | Decimals only | 106 ns | **18 ns** | 55 ns | 47 ns |

Finally, I had it rewrite the prototype as a research report to match the others in [simonw/research](https://github.com/simonw/research) by prompting this:

> `Clone simonw/research from GitHub and turn your above investigation into a research report as seen in that repository - you can give me a zip file to download that contains your new folder`

Here's [the resulting report](https://github.com/simonw/research/tree/main/sqlite-parse-number-c-vs-rust#readme).

Tags: [c](https://simonwillison.net/tags/c), [research](https://simonwillison.net/tags/research), [sqlite](https://simonwillison.net/tags/sqlite), [rust](https://simonwillison.net/tags/rust), [claude](https://simonwillison.net/tags/claude)
