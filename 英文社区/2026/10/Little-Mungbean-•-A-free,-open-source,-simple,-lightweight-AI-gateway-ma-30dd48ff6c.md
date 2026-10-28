---
title: "Little Mungbean • A free, open-source, simple, lightweight AI gateway manager"
source: "Hugging Face Forums"
category: "英文社区"
score: 60
published: "2026-10-28T23:57:03+08:00"
link: "https://discuss.huggingface.co/t/little-mungbean-a-free-open-source-simple-lightweight-ai-gateway-manager/191137"
tags: ["Little Mungbean", "AI 网关", "多供应商"]
---

# Little Mungbean • A free, open-source, simple, lightweight AI gateway manager

论坛发布开源轻量 AI 网关管理器 Little Mungbean，可统一切换 Codex、Claude 客户端与多供应商配置。

[阅读原文](https://discuss.huggingface.co/t/little-mungbean-a-free-open-source-simple-lightweight-ai-gateway-manager/191137)

## 内容

Little Mungbean • A free, open-source, simple, lightweight AI gateway manager that lets Codex and Claude clients share a switchable, observable local gateway with multi-provider management, local protocol conversion, model injection, MCP Server and Skills management, and usage statistics…

<https://github.com/znnz-api/Little-Mungbean>

[![1](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/1/b/1bb4898d82c12b71c7b6714fdf64f2134117e1fc_2_482x500.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/1/b/1bb4898d82c12b71c7b6714fdf64f2134117e1fc.jpeg "1")

* ![:rocket:](https://emoji.discourse-cdn.com/apple/rocket.png?v=15 ":rocket:") **One-click client installation** • Install Codex CLI, Codex Desktop, Claude Code, and Claude Desktop from Little-Mungbean.
* ![:shuffle_tracks_button:](https://emoji.discourse-cdn.com/apple/shuffle_tracks_button.png?v=15 ":shuffle_tracks_button:") **Multi-provider management** • Save multiple provider endpoints and API Keys, rename entries, reorder them by dragging, and switch quickly.
* ![:counterclockwise_arrows_button:](https://emoji.discourse-cdn.com/apple/counterclockwise_arrows_button.png?v=15 ":counterclockwise_arrows_button:") **Provider switching** • After changing a provider endpoint or API Key, click **Restart • Connect** to restart the selected Agent client and reload its configuration.
* ![:locked_with_key:](https://emoji.discourse-cdn.com/apple/locked_with_key.png?v=15 ":locked_with_key:") **Account mode switching** • Switch between local gateway mode and the client’s official account mode without signing out, while restoring the original configuration automatically.
* ![:electric_plug:](https://emoji.discourse-cdn.com/apple/electric_plug.png?v=15 ":electric_plug:") **Independent client connections** • Manage installation, runtime, connection state, and gateway routing for all four Agent clients separately. On macOS, desktop clients launch through the system application service with their own resource attribution in Activity Monitor. Managed CLI terminal identities survive Little-Mungbean restarts so model lists can be switched again; terminals left by older builds need to be closed once before the first connection with the new build.
* ![:toolbox:](https://emoji.discourse-cdn.com/apple/toolbox.png?v=15 ":toolbox:") **MCP Server management and registry** • Add local MCP servers or install them from the registry; edit, search, enable or disable, and remove servers; manage support for multiple Agent clients; and visit MCP server websites.
* ![:books:](https://emoji.discourse-cdn.com/apple/books.png?v=15 ":books:") **Skills management and registry** • Add local Skills or install them from the registry; import directories or ZIP archives; edit, search, enable or disable, and remove Skills; and manage support for multiple Agent clients. Visit Skill websites. To import a ZIP into Claude Desktop, use Customize > Skills. ZIP files are saved to the `Little-Mungbean-Skills` folder in Downloads by default.
* ![:scissors:](https://emoji.discourse-cdn.com/apple/scissors.png?v=15 ":scissors:") **Native text menus** • Right-click the main inputs and the MCP Server / Skills search and editor fields for Undo, Redo, Cut, Copy, Paste, and Select All. Uses native macOS and Windows menus; About and log windows support drag selection, Select All, and Copy.
* ![:puzzle_piece:](https://emoji.discourse-cdn.com/apple/puzzle_piece.png?v=15 ":puzzle_piece:") **Local protocol conversion** • Convert between OpenAI, Anthropic, Gemini, and other protocols locally. Same-family models are preferred for direct pass-through, and conversion can be toggled live. See the FAQ below.
* ![:inbox_tray:](https://emoji.discourse-cdn.com/apple/inbox_tray.png?v=15 ":inbox_tray:") **Gateway model management** • Fetch model lists from providers and hide legacy or unused models for each provider.
* ![:card_index_dividers:](https://emoji.discourse-cdn.com/apple/card_index_dividers.png?v=15 ":card_index_dividers:") **Model mapping injection** • Inject provider models into the Agent client model picker so they can be selected directly.
* ![:control_knobs:](https://emoji.discourse-cdn.com/apple/control_knobs.png?v=15 ":control_knobs:") **Per-client model lists** • Choose **Default models** or **Gateway models** independently for each client. Apply the selected list on the next **Start • Connect** or **Restart • Connect**. On macOS and Windows, Codex CLI appends `(From endpoint)` to the descriptions of default models that exactly match the fetched gateway catalog.
* ![:bar_chart:](https://emoji.discourse-cdn.com/apple/bar_chart.png?v=15 ":bar_chart:") **Provider usage statistics** • Track request counts and Token usage separately for each provider.
* ![:light_bulb:](https://emoji.discourse-cdn.com/apple/light_bulb.png?v=15 ":light_bulb:") **Real-time status detection** • Detect whether each Agent client is installed, running, and connected to the gateway.
* ![:shield:](https://emoji.discourse-cdn.com/apple/shield.png?v=15 ":shield:") **Protected configuration** • API Keys are encrypted locally, and the gateway listens only on the local loopback address.
* ![:computer_mouse:](https://emoji.discourse-cdn.com/apple/computer_mouse.png?v=15 ":computer_mouse:") **Client shortcuts and connection details** • Right-click a client card to open its configuration directory or copy the **Base URL** and **Token** for its current local connection to use with other tools.
* ![:memo:](https://emoji.discourse-cdn.com/apple/memo.png?v=15 ":memo:") **Runtime logs** • Record client startup, connection, restart, model injection, gateway operations, and MCP/Skills changes. Successful startup and restart logs include the local listening address; CLI logs also show configuration and working directories. Copy connection tokens from the client card menu.
* ![:clipboard:](https://emoji.discourse-cdn.com/apple/clipboard.png?v=15 ":clipboard:") **Request logs** • Record the Agent, provider, model, status code, Tokens, duration, time to first token, endpoint, and protocol conversion details.
* ![:globe_showing_europe_africa:](https://emoji.discourse-cdn.com/apple/globe_showing_europe_africa.png?v=15 ":globe_showing_europe_africa:") **Chinese and English UI** • Support localized interface text and log output.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/little-mungbean-a-free-open-source-simple-lightweight-ai-gateway-manager/191137)
