# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# MarkText

## Project Overview

MarkText is a WYSIWYG markdown editor built on Electron + Vue 3. It supports CommonMark, GitHub Flavored Markdown, math (KaTeX), Mermaid diagrams, PlantUML, and multiple editing modes (focus, typewriter, source-code).

- **Version**: see `package.json`
- **License**: MIT
- **Repository**: https://github.com/marktext/marktext

## Tech Stack

| Layer | Technology |
|---|---|
| Language | TypeScript 5.9 (strict mode) — `src/muya/` retained as JS via ambient shim |
| Desktop shell | Electron 42 |
| Build system | electron-vite 5 |
| Packaging | electron-builder 26 |
| Frontend framework | Vue 3 |
| State management | Pinia 3 |
| Routing | Vue Router 4 |
| UI library | Element Plus |
| Markdown engine | Muya (自研 WYSIWYG 引擎) |
| Source code mode | CodeMirror 5 |
| Math rendering | KaTeX |
| Diagram | Mermaid、flowchart.js、Snapsvg |
| Code highlighting | PrismJS |
| HTML sanitize | DOMPurify |
| HTML to Markdown | Turndown |
| Markdown to HTML | Snabbdom + snabbdom-to-html |
| Unit tests | Vitest 4 |
| E2E tests | Playwright |
| Package manager | pnpm >=10 (`packageManager: pnpm@10.33.4`) |
| Node.js minimum | >=20.19.0 (PR CI: Node 22.21.1 · release CI: Node 24.14.1) |

## Directory Structure

```
src/
  common/      Pure Node.js utilities — usable from main, preload, and renderer
  main/        Electron main process (IO, native dialogs, window management, auto-updater)
  preload/     Electron preload scripts (bridge to the renderer; renderer runs sandboxed
               with contextIsolation: true, nodeIntegration: false, sandbox: true
               since #4244 — all Node access flows through the typed contextBridge
               surface in src/preload/index.ts)
  renderer/    Vue 3 application (editor UI, Pinia stores, components)
    src/
      components/    Vue single-file components
      store/         Pinia stores (editor.js, preferences.js, layout.js, …)
      pages/         Top-level Vue pages / routes
      router/        Vue Router configuration
  muya/        Core editor backend — primarily JS + DOM; avoids Electron APIs.
               Exception: src/muya/lib/parser/render/plantuml.js imports Node's `zlib`.
    lib/
      contentState/  Block structure and document transformations
      parser/        Markdown parser
      renderers/     WYSIWYG renderer
      ui/            Muya UI overlays (inline toolbar, emoji picker, etc.)
      utils/         Internal utilities

test/
  unit/        Vitest unit tests  → pnpm run test:unit
  e2e/         Playwright E2E tests → pnpm run test:e2e

static/        Static assets bundled into the app (icons, themes)
build/         electron-builder resources (icons, entitlements, NSIS script)
scripts/       Build utility scripts (postinstall, minify-locales, etc.)
out/           Compiled output from electron-vite (git-ignored)
dist/          Packaged installers from electron-builder (git-ignored)
```

## Development Workflow

```bash
# Install dependencies (runs scripts/postinstall.js automatically)
pnpm install

# Run in development mode
# Renderer hot-reloads automatically. Pressing Ctrl+R in the dev window reloads
# the renderer (which re-runs the preload script); changes to the main process
# require restarting `pnpm run dev`.
pnpm run dev

# Preview the last electron-vite build (no rebuild). PERF_TESTING=true is set automatically.
pnpm run start

# Build without packaging — fast path for verifying the renderer/main compile
pnpm run build:unpack

# Auto-format the repo with Prettier (separate from `lint`, which only checks)
pnpm run format

# Minify locale files (required for production builds, skip during dev)
pnpm run minify-locales

# Performance debugging — exposes a Node inspector on :5858 against the previewed build
pnpm run perf:inspect       # attach when ready
pnpm run perf:inspect-brk   # break on first line
```

## Build Commands

```bash
pnpm run build:win    # Windows x64 — NSIS installer + zip
pnpm run build:mac    # macOS x64 + arm64 — DMG + zip
pnpm run build:linux  # Linux — AppImage, snap, deb, rpm, tar.gz
```

All platform build scripts automatically run `minify-locales` and `electron-rebuild` before packaging.

## Testing

```bash
pnpm run test          # All unit tests (Vitest)
pnpm run test:unit     # Unit tests only
pnpm run test:e2e      # End-to-end tests (Playwright)
pnpm run lint          # ESLint (run before committing; not currently enforced by CI)
pnpm run typecheck     # vue-tsc --noEmit (run before committing; CI enforces)

# Run a single Vitest file or test name (specs live under test/unit/specs/)
pnpm exec vitest run test/unit/specs/markdown-basic.spec.js
pnpm exec vitest run -t 'partial test name'

# Run a single Playwright spec or a named test (specs live directly under test/e2e/)
pnpm exec playwright test test/e2e/launch.spec.js
pnpm exec playwright test -g 'partial test name'
```

## Code Style

Enforced by ESLint + Prettier. Run `pnpm run lint` and `pnpm run typecheck` before committing.

- 2-space indentation
- No semicolons
- Single quotes
- TypeScript with `strict: true`; see `docs/dev/TYPESCRIPT.md`
- Cross-process types live in `src/shared/types/`; ambient declarations in `src/types/`
- IPC channels are typed via the contract in `src/shared/types/ipc.ts`
- The renderer is fully sandboxed — every IPC and Node access goes through `window.electron.*` / `window.fileUtils.*` etc. (typed in `src/types/global.d.ts`)

## Architecture: Three-Process Electron Model

```
main process  (src/main/)
  ├── Full Node.js + Electron API access
  ├── IO, file system, native dialogs, auto-updater, spell checker
  ├── One instance per application launch
  └── Controls editor windows via IPC

preload  (src/preload/)
  ├── Bridge between main and renderer
  ├── Note: editor and preferences windows use contextIsolation: false +
  │   nodeIntegration: true (see src/main/config.js)
  └── Compiled to CommonJS

renderer  (src/renderer/)
  ├── One process per editor window (spawned by main)
  ├── Vue 3 + Pinia — all UI state and editor interaction
  ├── Hosts both Muya (WYSIWYG) and CodeMirror (source-code mode)
  └── Compiled to ES Modules only

Muya  (src/muya/)
  ├── Self-contained editor backend
  ├── Primarily avoids Electron APIs; uses Node's zlib for PlantUML encoding
  └── Handles markdown parsing, block data structure, document export, rendering
```

## Module Detail

### Main Process (`src/main/`)

| Directory | Responsibility |
|---|---|
| `app/` | 应用生命周期管理、初始化流程 |
| `windows/` | 窗口创建、管理、多窗口协调 |
| `menu/` | 原生菜单栏（File/Edit/Format/Paragraph/View/Window/Help） |
| `menu/actions/` | 菜单项对应的业务逻辑 |
| `menu/templates/` | 菜单模板定义（file/edit/format/paragraph/view/theme/window/dock/help） |
| `ipc/` | IPC 通道处理（与 renderer 通信） |
| `commands/` | 命令系统（命令注册与分发） |
| `filesystem/` | 文件读写操作 |
| `preferences/` | 用户偏好设置管理 |
| `dataCenter/` | 数据中心（持久化存储） |
| `editorBufferStore/` | 编辑器缓冲区管理（多标签页状态） |
| `contextMenu/` | 右键上下文菜单 |
| `keyboard/` | 快捷键管理、shortcut handler |
| `spellchecker/` | 拼写检查 |
| `cli/` | 命令行参数处理 |
| `utils/` | 工具函数 |

### Renderer Process (`src/renderer/src/`)

| Directory | Responsibility |
|---|---|
| `components/` | Vue 组件（titleBar、sideBar、editorWithTabs、search、commandPalette 等） |
| `pages/` | 页面级组件 |
| `store/` | Pinia 状态管理（editor、layout、project、preferences、notification 等） |
| `router/` | Vue Router 路由配置 |
| `i18n/` | 国际化 |
| `codeMirror/` | CodeMirror 集成（源码模式） |
| `services/` | 服务层（notification 等） |
| `contextMenu/` | 右键菜单（tabs、sideBar） |
| `commands/` | 渲染进程命令 |
| `bus/` | 事件总线 |
| `node/` | 节点操作工具 |
| `assets/` | 静态资源（styles、themes、icons、images） |
| `prefComponents/` | 偏好设置 UI 组件（general、editor、markdown、theme、keybindings、image、spellchecker） |

### Muya Editor Engine (`src/muya/lib/`)

| Directory | Responsibility |
|---|---|
| `contentState/` | 文档块级结构管理、文档转换 |
| `parser/` | Markdown 解析器（基于 marked 定制） |
| `renderers/` | WYSIWYG 渲染器 |
| `ui/` | 编辑器 UI 浮层组件 |
| `selection/` | 选区管理 |
| `eventHandler/` | 事件处理 |
| `config/` | 配置 |
| `prism/` | 代码高亮（PrismJS 集成） |
| `marktext/` | MarkText 特定扩展 |
| `utils/` | 工具函数 |
| `assets/` | 图标、样式、字体 |

### Muya UI Overlays (`src/muya/lib/ui/`)

| 组件 | 功能 |
|---|---|
| `formatPicker/` | 格式选择器（加粗、斜体等） |
| `linkTools/` | 链接编辑工具 |
| `imageToolbar/` | 图片工具栏 |
| `imagePicker/` | 图片选择器 |
| `imageSelector/` | 图片选择对话框 |
| `tablePicker/` | 表格尺寸选择器 |
| `tableTools/` | 表格操作工具 |
| `codePicker/` | 代码语言选择器 |
| `emojiPicker/` | Emoji 选择器 |
| `quickInsert/` | 快速插入菜单 |
| `frontMenu/` | 前置菜单 |
| `footnoteTool/` | 脚注工具 |
| `transformer/` | 块级元素转换器 |
| `tooltip/` | 提示框 |
| `baseFloat/` | 基础浮层组件 |
| `baseScrollFloat/` | 可滚动浮层组件 |

## IPC Conventions

Most IPC channels between main and renderer use the `mt::` prefix (e.g. `mt::open-new-tab`, `mt::file-saved`). Some internal channels do not follow this convention (e.g. `language-changed`).

See `docs/dev/IPC.md` for conventions and examples.

## Features

### 编辑功能

- **WYSIWYG 实时预览** — 所见即所得的 Markdown 编辑体验
- **源码模式** — CodeMirror 驱动的纯 Markdown 源码编辑
- **专注模式** — 只高亮当前段落，其余淡化
- **打字机模式** — 光标始终在屏幕中央
- **多标签页** — 同一窗口打开多个文件
- **多窗口** — 支持多窗口同时编辑

### Markdown 标准支持

- **CommonMark Spec** — 完整支持
- **GitHub Flavored Markdown (GFM)** — 表格、任务列表、删除线等
- **Pandoc Markdown** — 选择性支持（front matter 等）

### 格式支持

- **文本格式** — 粗体、斜体、下划线、删除线、上标、下标、高亮
- **行内代码** 和 **代码块**（支持语法高亮，200+ 语言）
- **行内数学** 和 **数学公式块**（KaTeX 渲染）
- **表格** — GFM 表格，支持可视化编辑
- **列表** — 有序列表、无序列表、任务列表
- **引用块**
- **HTML 块**
- **脚注**
- **Front Matter**（YAML/TOML）
- **水平线**

### 嵌入与图表

- **Mermaid 图表** — 流程图、时序图、甘特图等
- **PlantUML** — UML 图表
- **flowchart.js** — 流程图
- **Vega 图表** — 数据可视化
- **图片** — 支持本地图片、网络图片、剪贴板粘贴

### 文件操作

- **打开文件/文件夹** — 支持拖拽打开
- **保存/另存为**
- **自动保存**
- **文件移动/重命名**
- **最近打开的文件**
- **导入** — 支持导入其他格式
- **导出** — HTML（带样式）、PDF
- **打印**

### 编辑辅助

- **查找和替换** — 支持正则表达式
- **文件夹内查找** — 跨文件搜索
- **命令面板** — 快速访问所有命令
- **快捷键自定义**
- **拼写检查** — 多语言支持
- **Emoji 选择器**
- **快速插入** — 斜杠命令快速插入各种元素

### UI 与主题

- **35+ 内置主题** — 包括 Material Dark、Dracula、Nord、One Dark、Solarized、Tokyo Night、Catppuccin、Gruvbox、Rose Pine 等
- **自定义 CSS 主题**
- **侧边栏** — 文件树浏览
- **目录导航（TOC）**
- **标题栏**
- **标签栏**

### 国际化

- 支持 9 种语言：English、简体中文、繁體中文、日本語、한국어、Français、Español、Português、Deutsch

### 其他

- **自动更新** — 通过 electron-updater
- **命令行启动** — 支持 CLI 参数
- **窗口状态记忆** — 记住窗口位置和大小
- **跨平台** — macOS、Windows、Linux

## Key Data Flows

### 文件打开流程
```
用户点击打开 → main/filesystem 读取文件 → IPC 发送到 renderer
→ renderer/store/editor 更新状态 → Muya 解析并渲染
```

### 编辑流程
```
用户输入 → Muya contentState 更新块级结构 → Muya parser 解析
→ Muya renderer 更新 DOM → Pinia store 同步状态
```

### 保存流程
```
Ctrl+S → renderer 通知 main → main/filesystem 写入文件
→ IPC 返回保存结果 → renderer 更新标签状态
```

### IPC 通信模式
```
main ←→ preload (contextBridge) ←→ renderer
  │                                    │
  │  mt::file-saved                    │  mt::open-new-tab
  │  mt::editor-window-ready           │  mt::file-changed
  │  language-changed                  │  ...
  └────────────────────────────────────┘
```

## Path Aliases

Defined in `electron.vite.config.js`:
- `@` → `src/renderer/src`
- `common` → `src/common`
- `muya` → `src/muya`
- `@shared` → `src/shared`

## Further Reading

`docs/dev/` contains the deeper developer documentation referenced by this guide:

- `ARCHITECTURE.md` — process/module layering beyond the summary above
- `BUILD.md` — full platform build prerequisites (including the Arch Linux deps added recently)
- `DEBUGGING.md` — attaching debuggers to main/renderer processes
- `INTERFACE.md` — Muya and renderer public interfaces
- `IPC.md` — full IPC channel catalog and `mt::` conventions
- `LINUX_DEV.md` — Linux-specific dev environment setup
- `PERFORMANCE.md` — perf measurement workflow (pairs with `pnpm run perf:inspect`)
- `RELEASE.md` / `RELEASE_HOTFIX.md` — release process

## Important Build Notes

- **CommonJS vs ESM**: `main` and `preload` compile to CommonJS; `renderer` is ESM-only. Do not use `require()` in renderer code.
- **Minify locales**: `pnpm run minify-locales` must run before production builds. It is included in `build:win/mac/linux` but not in `dev`.
- **Native modules**: After changing Electron version, run `pnpm run rebuild-native` (`electron-rebuild -f`).
- **Hot reload**: The renderer hot-reloads via Vite HMR. `Ctrl+R` in the dev window reloads the renderer and re-runs the preload script. Changes to `main/` source are NOT picked up by a window reload — restart `pnpm run dev` to pick them up.
- **Path aliases** (defined in `electron.vite.config.js`): `@` → `src/renderer/src`, `common` → `src/common`, `muya` → `src/muya`. Imports from muya therefore look like `muya/lib/...`.

## Contribution

- Submit PRs to the **`develop`** branch (not `main`).
- Reference the related issue in the PR description.
- Run `pnpm run lint` before submitting.
- All PRs must pass CI before merge.
- See `.github/CONTRIBUTING.md` for the full contributing guide.

## Customizations (二次开发)

### 1. 拖拽文件打开功能

**实现日期**: 2026-06-06

**功能描述**:
- 支持直接在编辑页面拖入文件打开
- 如果当前窗口已有文件，拖入新文件时自动开启新窗口
- 拖拽时显示半透明遮罩层提示"释放打开文件"

**修改的文件**:

| 文件 | 修改内容 |
|------|---------|
| `src/renderer/src/pages/app.vue` | 添加拖拽事件处理（dragover/dragenter/dragleave/drop），拖拽遮罩层 UI |
| `src/main/app/index.ts` | 添加 `mt::drag-drop-open-file` IPC 处理器 |
| `src/shared/types/ipc.ts` | 添加新 IPC 通道类型定义 |
| `static/locales/*.json` | 添加 9 种语言的翻译（dragDrop.dropToOpen） |

**核心逻辑**:
```
拖入文件 → 渲染进程检测 drop 事件
  → 发送 mt::drag-drop-open-file IPC（附带文件路径 + hasCurrentFile 状态）
  → 主进程判断：
      - hasCurrentFile = false → 在当前窗口打开
      - hasCurrentFile = true → 创建新窗口打开
```

**IPC 通道**:
- `mt::drag-drop-open-file`: `[fileList: string[], hasOpenFiles: boolean]`

### 2. 中文菜单汉化

**实现日期**: 2026-06-06

**功能描述**:
- 将菜单栏界面语言设置为简体中文
- 支持 9 种语言，当前默认使用中文

**修改方式**:
- 修改偏好设置文件：`~/Library/Application Support/marktext-dev/preferences.json`
- 将 `"language": "en"` 改为 `"language": "zh-CN"`

**语言代码对照**:
| 语言 | 代码 |
|------|------|
| English | en |
| 简体中文 | zh-CN |
| 繁體中文 | zh-TW |
| 日本語 | ja |
| 한국어 | ko |
| Français | fr |
| Español | es |
| Português | pt |
| Deutsch | de |

**菜单翻译文件位置**: `static/locales/*.json`
