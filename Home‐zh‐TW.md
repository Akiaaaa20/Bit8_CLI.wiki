# BIT8_CLI Wiki

[[English|Home]] | **繁體中文** | [[日本語|Home-ja]] | [[한국어|Home-ko]]

歡迎來到 **BIT8_CLI** 官方文件 Wiki。

BIT8_CLI 是一個以 Rust 開發、由 Lua 驅動的小型 2D 遊戲 Runtime 與開發工具組。

遊戲運行於固定的 64×64 framebuffer，並使用 Lua 5.4 編寫遊戲邏輯。BIT8_CLI 提供 Map、Node、Sprite 與 Animation、Collision、Camera、Language Service、VS Code 開發工具，以及與 Editor 無關的 Host Protocol。

> **Main 組裝遊戲，Node 活在遊戲裡。**

## 目前版本

**BIT8_CLI 0.1.0**

0.1.0 是 BIT8_CLI 的第一個公開版本。

目前提供 **macOS ARM64（Apple Silicon）** 的預先建置版本。

## 開始使用

第一次使用 BIT8_CLI？可以從這裡開始：

1. [[安裝|Installation-zh-TW]]
2. [[建立第一個專案|Your-First-Project-zh-TW]]
3. [[語言基礎|Language-Basics-zh-TW]]
4. [[Runtime API|Runtime-API-zh-TW]]

## 核心系統

- [[Asset 與 Tilesheet|Assets-and-Tilesheets-zh-TW]]
- [[Map|Maps-zh-TW]]
- [[Node|Nodes-zh-TW]]
- [[Sprite 與 Animation|Sprites-and-Animation-zh-TW]]
- [[Collision|Collision-zh-TW]]
- [[Camera|Camera-zh-TW]]

## 開發工具

- [[CLI Reference|CLI-Reference-zh-TW]]
- [[VS Code Extension|VS-Code-Extension-zh-TW]]
- [[Map Workspace|Map-Workspace-zh-TW]]
- [[Language Service|Language-Service-zh-TW]]
- [[Host Protocol|Host-Protocol-zh-TW]]

## 技術參考

- [[專案結構|Project-Structure-zh-TW]]
- [[Runtime API|Runtime-API-zh-TW]]
- [[檔案格式|File-Formats-zh-TW]]
- [[Architecture|Architecture-zh-TW]]
- [[FAQ|FAQ-zh-TW]]

## 平台支援

### 預先建置版本

- macOS ARM64 / Apple Silicon

其他平台只有在 BIT8_CLI 的正式 Release 中提供對應的預先建置檔案後，才應視為正式提供該平台的 Binary。

## 文件語言

本 Wiki 提供：

- English
- 繁體中文（台灣）
- 日本語
- 한국어

可以使用每個頁面頂部的語言選擇器切換語言。

## License

BIT8_CLI 採用 MIT License。

Copyright (c) 2026 AKI