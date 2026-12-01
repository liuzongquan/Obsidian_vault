---
title: "Control Agents in JetBrains IDEs Right From Your Phone"
source: "The JetBrains Blog"
category: "人工智能"
score: 72
published: "2026-12-01T19:30:00+08:00"
link: "https://blog.jetbrains.com/air/2026/12/air-mobile-app/"
tags: ["JetBrains Air", "手机控制Agent", "iOS安卓"]
---

# Control Agents in JetBrains IDEs Right From Your Phone

JetBrains推出Air移动端App，可在iOS和安卓手机上接收Agent通知并批准权限请求、回答问题。

[阅读原文](https://blog.jetbrains.com/air/2026/12/air-mobile-app/)

## 内容

Air, the agentic layer for JetBrains IDEs, is now available as a handy mobile app for both iOS and Android. The app connects to the [Air plugin](https://plugins.jetbrains.com/plugin/33314-air) in your JetBrains IDE, so you can start an agent, walk away from your desk, and give it new input on your phone whenever it requests it.

Get the Air mobile app

Works on iOS and Android.

[App Store](https://jb.gg/air-app-blog-ios)
[Google Play](https://jb.gg/air-app-blog-android)

[![QR code to download the Air mobile app](https://blog.jetbrains.com/wp-content/uploads/2026/12/air-mobile-app-download-qr-air-logo.png)](https://jb.gg/air-app-blog-qr)

Even in *Auto* mode, local agents still stop and wait for you. They ask for permission to run a command, give you a choice of options for their next steps, or simply finish their current task and wait for the next prompt. If you run several agents at once, they can all be waiting on you at the same time. Most of these stops need a *yes*, or you’re given a choice of options, and you don’t necessarily have to look at the code to give one.

Now you can give that input from your phone. The app also tells you when an agent needs you or has finished, so you know where your agents are without having to go back to your computer.

**The app is free.** It works with Air in any JetBrains IDE, version 2026.3 or later, including IntelliJ IDEA, PyCharm, WebStorm, GoLand, PhpStorm, RubyMine, RustRover, CLion, DataGrip, and Rider. You need a JetBrains Account, the latest update of the Air plugin, and *Remote Control* enabled to get everything up and running.

## What you can do from the phone

* **Get notified** when an agent needs your approval, needs input, finishes, or fails. You choose which of these notifications you get.
* **Approve or reject** a permission request after you see the exact command or file edit.
* **Answer** the agent’s questions by tapping one of its options or by giving a short reply.
* **Dictate a prompt** or a reply instead of typing it.
* **Send follow-ups** while the agent is busy. They are then queued, and you can reorder or remove them at will. If an agent goes the wrong way, you can stop it from the app, too.
* **Start a new session** in a project that’s open in your IDE, and pick the agent, model, mode, and reasoning effort. The available modes depend on the agent you choose.
* **Follow a session** as it runs: the agent’s messages, plans, and tool calls.
* **Look through the changes** an agent made, attach images and files, and search your sessions.

The phone and the IDE share the same session. Approve a command on the phone, and the IDE reflects it as approved. Start a session on the phone, and it runs in your IDE.

## Which agents work on the phone

Every agent you run in the Air chat is available on your phone: Junie, Codex, GitHub Copilot, OpenCode, Gemini, Pi, other agents you’ve installed through Air, and Claude with an API key or JetBrains AI.

On the *Agents* page in Air, you choose whether each agent runs in the chat or in the terminal. Agents set to the terminal don’t appear on the phone, and you can’t steer them from there.

This affects Claude with a Claude Pro or Max subscription. Anthropic doesn’t allow its subscriptions in third-party chats, so Air runs Claude with a subscription in *Terminal* mode only, and those sessions stay on your computer. To steer Claude in IDE from your phone, run it in the Air chat with an API key or [JetBrains AI](https://www.jetbrains.com/store/ai/?section=personal&billing=monthly).

## Pair the app with your IDE

You pair each IDE once. Before you start, it’s important to check that:

* Your IDE is version 2026.3 or later on Windows, macOS, or Linux, and you’re signed in to your JetBrains Account. You don’t need a JetBrains AI subscription.
* Your phone runs iOS 17 or later, or Android 8 or later. Tablets and landscape mode aren’t currently supported.

Air mobile app walkthrough

1. Update the Air plugin to version 263.7307.330 or later. Open *Settings | Plugins*, go to the *Installed* tab, find *Air*, click *Update*, and restart the IDE. If Air isn’t on the *Installed* tab, install it from the *Marketplace* tab.
2. Go to *Settings | AI | Air | Remote Control*, or click the gear icon at the bottom of the *Agent Sessions* tool window and select *Remote Control*.
3. Select *Allow remote connections*. If you haven’t paired a phone yet, a QR code that leads to the app appears on the page.
4. Scan the QR code with your phone and install the app.
5. Open the app, tap *Log In*, and sign in with the same JetBrains Account you use in the IDE. If your account belongs to an organization, pick the workspace.
6. Open the *Remote* tab and tap your IDE.
7. The IDE shows a pairing dialog. Check that the phone shows the same six-digit code, and click *Allow*.

After that, the app reconnects to the IDE on its own whenever the IDE is running. You’ll see the code again if you sign out of the app, reinstall it, remove the IDE from the app, or revoke the phone in the IDE. Each new IDE you add gets its own code. The first time you open or start a session, the app asks for permission to send notifications. Be sure to allow it, or you won’t hear from your agents while you’re away!

If your IDE doesn’t appear on the *Remote* tab, check that the IDE is running, that *Allow remote connections* is selected, that the Air plugin is up to date, and that you signed in with the same JetBrains Account on both devices. This often happens when one device uses a personal account and the other a work account.

### Before you walk away from your computer

The phone reaches your agents only while the IDE is running and the computer is awake. On the *Remote Control* settings page, set *Keep this machine awake* to *Only while plugged in* or *Always*. The default is *Never*, and a laptop still sleeps when you close the lid. If you already keep your computer awake with another tool, that works too. On Linux, the option isn’t available, but your system’s power settings do the same job.

## Try it with a real task

Open a project in your IDE, then pick up your phone:

1. Start a new session and pick the agent and the model you want to work with.
2. Dictate the task. Something simple works, like asking the agent to cover part of your code with tests.
3. While the agent works, send it a follow-up from the phone.
4. Lock the phone and go do something else. When the agent needs you, it will ping you. Just tap the notification to open the session and give your input.

## FAQ

**What’s sent between my phone and my computer?**

The conversation with the agent, including any code snippets and diffs it shows. Your repository and credentials stay on your machine. The connection is end-to-end encrypted, and so are notifications: Apple, Google, and JetBrains servers see only encrypted data.

**Do my phone and my computer need to be on the same network?**

No. The IDE and the phone both connect out to a relay that JetBrains runs. The relay only passes encrypted data along and keeps sessions in memory, not on disk.

**What happens when my laptop goes to sleep?**

The app shows the IDE as offline. You can still read your pre-existing sessions, and they catch up when the IDE reconnects, without the need to pair again. To keep using your agents from your phone, your computer needs to stay awake while you’re away. Enabling the *Keep this machine awake* option helps with that, but closing a laptop lid still puts it to sleep.

**Will I get a notification for every little thing?**

No. A notification comes only after about 30 seconds of no IDE or app activity, so you don’t get one for something you’re already looking at. If you read the session somewhere else, the notification disappears.

**What can’t I do from the phone?**

You can’t edit files or run terminal commands yourself, and *Terminal*-mode sessions don’t appear. A system password dialog or a macOS permission prompt still needs you at your computer. For a full code review, open the changes in the IDE.

**Is the app really free?**

Yes. The app and remote control are free. The agents themselves are billed as they are in your IDE today, through your API key, your plan, or the [JetBrains AI](https://www.jetbrains.com/store/ai/?section=personal&billing=monthly) credits you already use.

**Can I pair more than one computer?**

Yes, for example, your work laptop and your home desktop. You switch between them in the app.

**I lost my phone. How do I disconnect it?**

In the IDE, go to *Settings | AI | Air | Remote Control* and click *Revoke* next to your phone, which should be listed under *Paired devices*.

**Why not use each agent’s own mobile app?**

The Air app is a remote control for your IDE. Every agent you use in the Air chat is in one app, so you don’t need a separate app for each of them.

**What’s the *Cloud* tab?**

It lists agents that run in the cloud instead of on your computer. For now, they’re available only to organizations with JetBrains AI seats and cloud agents enabled, so with a personal account, the *Cloud* tab stays empty. We wanted to deliver Remote Control first, and we’ll keep working on cloud agents in the app.

**Can my company turn Remote Control off?**

Yes. If you use Air through your company’s JetBrains organization, your admins can turn Remote Control off in [JetBrains Console](https://console.jetbrains.cloud/). If they do, the *Remote Control* settings page in your IDE tells you so. If you have a personal JetBrains Account, this doesn’t apply to you.

## Tell us what’s missing

Download the app, pair it with your IDE, and give an agent its next task from your phone. Then tell us in the comments how you like it and which features you’d like us to add. The team reads the comments and answers them. We want the Air mobile app to be a pleasant and joyful experience, and your feedback helps us make that a reality!

Get the Air mobile app

Works on iOS and Android.

[App Store](https://jb.gg/air-app-blog-ios)
[Google Play](https://jb.gg/air-app-blog-android)

[![QR code to download the Air mobile app](https://blog.jetbrains.com/wp-content/uploads/2026/12/air-mobile-app-download-qr-air-logo.png)](https://jb.gg/air-app-blog-qr)
