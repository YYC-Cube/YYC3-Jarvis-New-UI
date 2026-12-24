# JARVIS 新界面 — YYC3-Jarvis-New-UI

![YYC³ Family Banner](public/yyc3-family.png)

> **_YYC³_**（YanYuCloudCube™ · 注册商标）
> _言启象限 | 语枢未来_
> **_Words Initiate Quadrants, Language Serves as Core for Future_**
> _万象归元于云枢 | 深栈智启新纪元_
> **_All things converge in cloud pivot; Deep stacks ignite a new era of intelligence_**

**中文** | [English](#english)

[![CI](https://github.com/YYC-Cube/YYC3-Jarvis-NewUI/actions/workflows/ci.yml/badge.svg)](https://github.com/YYC-Cube/YYC3-Jarvis-NewUI/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.0.1-green.svg)](package.json)
[![React](https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=white)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-6-646cff?logo=vite&logoColor=white)](https://vite.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tested with Vitest](https://img.shields.io/badge/tested_with-Vitest_5-729b1b?logo=vitest&logoColor=white)](tests/smoke.test.ts)
[![Contributing](https://img.shields.io/badge/contributions-welcome-orange)](CONTRIBUTING.md)
[![Code of Conduct](https://img.shields.io/badge/code_of_conduct-required-red)](CODE_OF_CONDUCT.md)
[![Security Policy](https://img.shields.io/badge/security-policy-blueviolet)](SECURITY.md)
[![Coverage](https://img.shields.io/badge/coverage-100%25-brightgreen)](./vitest.config.ts) <!-- yyc3:coverage-badge -->

JARVIS 风格 AI 助手 HUD 界面：赛博科幻玻璃拟态面板、AI 核心、系统监控、命令控制台、语音条（本地模拟）、扫描与应用网格。基于 React 18 + motion + Vite 6 + Tailwind CSS 4，纯本地运行。Developed by **YYC³ Team** · YYC³ (YanYuCloudCube™).

## 🌍 设计语言 · Design Language

**双语全局全维度覆盖 / Bilingual global coverage in all dimensions**

- 当前语种 / Current language：**中文 / Chinese**（默认显示 / default display）
- 副语种 / Secondary language：English
- 可安装 YYC³ 自研语言包 / Installable YYC³ self-developed i18n package：

```bash
npm i @yyc3/i18n-core
```

> @yyc3/i18n-core 是 YYC³（YanYuCloudCube）智能应用链中的国际化基础设施层，为整个生态提供多语言、AI翻译、MCP协议集成能力。它不仅是一个独立的 i18n 框架，更是 YYC³ 生态「五高五标五化五维」核心理念在国际化领域的具体落地。
>
> @yyc3/i18n-core is the i18n infrastructure layer of the YYC³ (YanYuCloudCube) intelligent application chain, providing multilingual support, AI translation and MCP protocol integration. It is not only an independent i18n framework, but also a concrete implementation of the YYC³ "Five-High, Five-Standard, Five-Transformation, Five-Dimension" core philosophy in the internationalization domain.

## 特性

- **HUD 布局**（`src/app/App.tsx`，271 行）：Orbitron / Share Tech Mono / Rajdhani 三字体体系与玻璃拟态面板（`glassPanel`），PanelTab 切换四大功能区。
- **16 个 HUD 组件**（`src/app/components/`，共 3514 行）：AICore、SystemMonitor、MemoryPanel、CommandConsole、SearchPanel、VoiceBar、ScanningPanel、AppGrid、AppDock、SettingsPanel、GesturePanel、NotificationSystem、TopBar、Background 等。
- **全局状态**（`src/app/context/AppContext.tsx`，165 行）：Context + useState/useCallback 管理 AI 状态机（idle 等）、消息流、通知、扫描与应用网格开关。
- **语音条模拟**（`VoiceBar.tsx`，250 行）：语音指令本地模拟处理与通知反馈。
- **动效**：motion/react 的 `AnimatePresence` 面板过渡与霓虹辉光视觉。

## 快速开始

```bash
pnpm install
pnpm run dev
pnpm exec tsc --noEmit
pnpm run test
pnpm run build
```

## 架构

```mermaid
flowchart LR
    A["index.html → src/main.tsx 入口"] --> B["AppProvider 全局状态"]
    B --> C["App HUD 布局 + PanelTab"]
    C --> D["AICore / SystemMonitor / MemoryPanel"]
    C --> E["CommandConsole / SearchPanel / VoiceBar"]
    C --> F["ScanningPanel / AppGrid / AppDock"]
    C --> G["NotificationSystem / TopBar / Background"]
```

| 模块 | 职责 |
| --- | --- |
| `index.html` | 挂载点（`#root`） |
| `src/main.tsx` | React 应用入口 |
| `src/app/App.tsx` | HUD 布局与功能区切换 |
| `src/app/context/AppContext.tsx` | AI 状态、消息、通知、面板开关的全局状态 |
| `src/app/components/` | 16 个 HUD 面板组件 |
| `src/styles/` | Tailwind CSS 4 样式 |
| `tests/smoke.test.ts` | 基线冒烟测试（挂载点与包名校验） |

## 安全与隐私

- 纯本地演示：无账号、无上传、无追踪与遥测，HUD 状态与消息留在浏览器。
- 语音指令为本地模拟，语音数据不外发；不调用任何外部 AI 服务。

## 文档

<!-- yyc3:dev-docs -->
> 📘 开发者文档：[目录索引](./docs/yyc3-jarvis-new-ui/README.md) · [架构说明](./docs/yyc3-jarvis-new-ui/yyc3-jarvis-new-ui-架构说明.md) · [快速开始与构建测试](./docs/yyc3-jarvis-new-ui/yyc3-jarvis-new-ui-快速开始-构建测试.md) · [发布运维与 FAQ](./docs/yyc3-jarvis-new-ui/yyc3-jarvis-new-ui-发布运维-FAQ.md) · [文档总索引](./docs/README.md)


| 文档 | 说明 |
| --- | --- |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 贡献指南 |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | 社区行为准则 |
| [SECURITY.md](SECURITY.md) | 安全政策 |
| [docs/logs](docs/logs) | 会话日志 |

## 许可证

MIT — 见 [LICENSE](LICENSE)。

---

## English

A JARVIS-style AI assistant HUD interface: cyber sci-fi glassmorphism panels, AI core, system monitor, command console, voice bar (locally simulated), scanning and app grid. Built with React 18, motion, Vite 6 and Tailwind CSS 4, fully local. Developed by **YYC³ Team** · YYC³ (YanYuCloudCube™).

### Features

- **HUD layout** (`src/app/App.tsx`, 271 lines): Orbitron / Share Tech Mono / Rajdhani typography with glassmorphism panels (`glassPanel`); PanelTab switches the four functional zones.
- **16 HUD components** (`src/app/components/`, 3514 lines total): AICore, SystemMonitor, MemoryPanel, CommandConsole, SearchPanel, VoiceBar, ScanningPanel, AppGrid, AppDock, SettingsPanel, GesturePanel, NotificationSystem, TopBar, Background and more.
- **Global state** (`src/app/context/AppContext.tsx`, 165 lines): Context + useState/useCallback managing the AI state machine (idle…), message stream, notifications, scanning and app-grid toggles.
- **Voice bar simulation** (`VoiceBar.tsx`, 250 lines): locally simulated voice command processing with notification feedback.
- **Motion**: `AnimatePresence` panel transitions and neon glow visuals.

### Quick Start

```bash
pnpm install
pnpm run dev
pnpm exec tsc --noEmit
pnpm run test
pnpm run build
```

### Architecture

```mermaid
flowchart LR
    A["index.html → src/main.tsx entry"] --> B["AppProvider global state"]
    B --> C["App HUD layout + PanelTab"]
    C --> D["AICore / SystemMonitor / MemoryPanel"]
    C --> E["CommandConsole / SearchPanel / VoiceBar"]
    C --> F["ScanningPanel / AppGrid / AppDock"]
    C --> G["NotificationSystem / TopBar / Background"]
```

### Security / Privacy

- Fully local demo: no accounts, no uploads, no tracking or telemetry — HUD state and messages stay in the browser.
- Voice commands are simulated locally; no speech data is transmitted and no external AI service is called.

### License

MIT — see [LICENSE](LICENSE).

---

<p align="center">
  <b>YYC³</b>（YanYuCloudCube™ · 注册商标）<br>
  言启象限 | 语枢未来<br>
  <i>Words Initiate Quadrants, Language Serves as Core for Future</i><br>
  万象归元于云枢 | 深栈智启新纪元<br>
  <i>All things converge in cloud pivot; Deep stacks ignite a new era of intelligence</i><br>
  <sub>© 2026 YanYuCloudCube™（YYC³）· <a href="mailto:admin@0379.email">admin@0379.email</a></sub>
</p>
