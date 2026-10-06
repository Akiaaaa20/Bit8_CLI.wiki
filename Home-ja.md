# BIT8_CLI Wiki

[[English|Home]] | [[繁體中文|Home-zh-TW]] | **日本語** | [[한국어|Home-ko]]

**BIT8_CLI** 公式ドキュメント Wiki へようこそ。

BIT8_CLI は、Rust で開発された Lua 駆動の小型 2D ゲーム Runtime / 開発ツールキットです。

ゲームは固定 64×64 framebuffer 上で動作し、ゲームロジックには Lua 5.4 を使用します。BIT8_CLI は Map、Node、Sprite / Animation、Collision、Camera、Language Service、VS Code 開発ツール、そして Editor に依存しない Host Protocol を提供します。

> **Main はゲームを組み立て、Node はゲームの中で生きる。**

## 現在のバージョン

**BIT8_CLI 0.1.0**

0.1.0 は BIT8_CLI の最初の公開リリースです。

現在、**macOS ARM64（Apple Silicon）** 向けのビルド済みバージョンを提供しています。

## はじめに

BIT8_CLI を初めて使う場合は、ここから始めてください。

1. [[インストール|Installation-ja]]
2. [[最初のプロジェクト|Your-First-Project-ja]]
3. [[言語の基礎|Language-Basics-ja]]
4. [[Runtime API|Runtime-API-ja]]

## コアシステム

- [[Asset と Tilesheet|Assets-and-Tilesheets-ja]]
- [[Map|Maps-ja]]
- [[Node|Nodes-ja]]
- [[Sprite と Animation|Sprites-and-Animation-ja]]
- [[Collision|Collision-ja]]
- [[Camera|Camera-ja]]

## 開発ツール

- [[CLI Reference|CLI-Reference-ja]]
- [[VS Code Extension|VS-Code-Extension-ja]]
- [[Map Workspace|Map-Workspace-ja]]
- [[Language Service|Language-Service-ja]]
- [[Host Protocol|Host-Protocol-ja]]

## 技術リファレンス

- [[プロジェクト構成|Project-Structure-ja]]
- [[Runtime API|Runtime-API-ja]]
- [[ファイル形式|File-Formats-ja]]
- [[Architecture|Architecture-ja]]
- [[FAQ|FAQ-ja]]

## プラットフォームサポート

### ビルド済みバージョン

- macOS ARM64 / Apple Silicon

その他のプラットフォームについては、対応するビルド済みバイナリが BIT8_CLI の正式な Release で公開された場合にのみ、公式に提供されているものとして扱われます。

## ドキュメント言語

この Wiki は以下の言語で提供されています。

- English
- 繁體中文（台灣）
- 日本語
- 한국어

各ページ上部の言語セレクターから表示言語を切り替えることができます。

## License

BIT8_CLI は MIT License のもとで公開されています。

Copyright (c) 2026 AKI