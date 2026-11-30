---
title: "Stream a Vercel Sandbox desktop to your browser"
source: "Vercel News"
category: "行业资讯"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://vercel.com/changelog/stream-a-vercel-sandbox-desktop-to-your-browser"
tags: ["screen-relay", "Vercel Sandbox", "桌面串流"]
---

# Stream a Vercel Sandbox desktop to your browser

Vercel 开源 screen-relay，可将沙箱桌面实时串流到浏览器并交给 Agent 操作。

[阅读原文](https://vercel.com/changelog/stream-a-vercel-sandbox-desktop-to-your-browser)

## 内容

You can now stream the desktop of a Vercel Sandbox to your browser with [screen-relay](https://github.com/vercel-labs/screen-relay), an open-source tool from Vercel Labs. Anything displayed on the desktop streams live, like a browser, Blender, a game, or a terminal. You can control it in your browser, or watch your agent control the same desktop with the screen-relay CLI.

To try it from your terminal, install and sign in to [Sandbox CLI](https://vercel.com/docs/sandbox/cli-reference#installation) 4.12.0 or later.

The prebuilt image includes screen-relay and a desktop, so you can start streaming in seconds. The last command prints a viewer link with an access token. Open the full link in your browser. Anyone with it can view and control the desktop, so keep it private.

Only one viewer or agent can control input at a time. To let your agent take over while you watch, select **Release control** in the viewer.

Learn more in the [screen-relay for Vercel Sandbox documentation](https://vercel.com/docs/sandbox/examples/desktop-streaming).

[Read more](https://vercel.com/changelog/stream-a-vercel-sandbox-desktop-to-your-browser)
