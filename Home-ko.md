# BIT8_CLI Wiki

[[English|Home]] | [[繁體中文|Home-zh-TW]] | [[日本語|Home-ja]] | **한국어**

**BIT8_CLI** 공식 문서 Wiki에 오신 것을 환영합니다.

BIT8_CLI는 Rust로 개발된 Lua 기반의 소형 2D 게임 Runtime 및 개발 툴킷입니다.

게임은 고정된 64×64 framebuffer에서 실행되며 게임 로직에는 Lua 5.4를 사용합니다. BIT8_CLI는 Map, Node, Sprite 및 Animation, Collision, Camera, Language Service, VS Code 개발 도구와 Editor에 독립적인 Host Protocol을 제공합니다.

> **Main은 게임을 구성하고, Node는 게임 안에서 살아갑니다.**

## 현재 버전

**BIT8_CLI 0.1.0**

0.1.0은 BIT8_CLI의 첫 번째 공개 릴리스입니다.

현재 **macOS ARM64 (Apple Silicon)**용 사전 빌드 버전을 제공합니다.

## 시작하기

BIT8_CLI를 처음 사용한다면 여기에서 시작하세요.

1. [[설치|Installation-ko]]
2. [[첫 번째 프로젝트|Your-First-Project-ko]]
3. [[언어 기초|Language-Basics-ko]]
4. [[Runtime API|Runtime-API-ko]]

## 핵심 시스템

- [[Asset 및 Tilesheet|Assets-and-Tilesheets-ko]]
- [[Map|Maps-ko]]
- [[Node|Nodes-ko]]
- [[Sprite 및 Animation|Sprites-and-Animation-ko]]
- [[Collision|Collision-ko]]
- [[Camera|Camera-ko]]

## 개발 도구

- [[CLI Reference|CLI-Reference-ko]]
- [[VS Code Extension|VS-Code-Extension-ko]]
- [[Map Workspace|Map-Workspace-ko]]
- [[Language Service|Language-Service-ko]]
- [[Host Protocol|Host-Protocol-ko]]

## 기술 레퍼런스

- [[프로젝트 구조|Project-Structure-ko]]
- [[Runtime API|Runtime-API-ko]]
- [[파일 형식|File-Formats-ko]]
- [[Architecture|Architecture-ko]]
- [[FAQ|FAQ-ko]]

## 플랫폼 지원

### 사전 빌드 버전

- macOS ARM64 / Apple Silicon

다른 플랫폼은 해당 플랫폼용 사전 빌드 바이너리가 BIT8_CLI의 공식 Release를 통해 배포된 경우에만 공식적으로 제공되는 것으로 간주해야 합니다.

## 문서 언어

이 Wiki는 다음 언어로 제공됩니다.

- English
- 繁體中文（台灣）
- 日本語
- 한국어

각 페이지 상단의 언어 선택기를 사용해 언어를 전환할 수 있습니다.

## License

BIT8_CLI는 MIT License로 공개됩니다.

Copyright (c) 2026 AKI