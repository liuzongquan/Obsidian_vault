---
title: "Remotely unplugging a USB device on my Mac, without touching it"
source: "Jeff Geerling"
category: "综合"
score: 62
published: "2026-11-27T13:18:00+08:00"
link: "https://www.jeffgeerling.com/blog/2026/remote-control-usb-hub/"
tags: ["USB设备", "远程调试", "固件刷写"]
---

# Remotely unplugging a USB device on my Mac, without touching it

作者介绍通过可控USB Hub远程断电重插Mac上的USB-C设备，以恢复刷固件失败的调试流程。

[阅读原文](https://www.jeffgeerling.com/blog/2026/remote-control-usb-hub/)

## 内容

Tonight I was remote debugging a USB-C device with custom firmware, which was plugged into my Mac Studio at work. I was accessing it over a WireGuard VPN tunnel.

![Front of M4 Max Mac Studio](https://www.jeffgeerling.com/blog/2026/remote-control-usb-hub/m4-max-mac-studio-front.jpeg)

Part of the debugging process involves flashing firmware to the device using [MIDI SysEx messages](https://www.sweetwater.com/sweetcare/articles/how-do-i-send-and-receive-sysex-on-pc-or-mac/), and while handy, this technique can also be flaky, leaving the device in a partially-flashed state that needs a physical re-plug to recover from.
