# 思维导图 · Mind Map

**从一句话开始，沿着思路把整张图写出来。**

我们把一套通用绘图软件改造成了专门梳理思路的独立项目。首页用缩略图找回文件，画布把常用操作放到节点和连线旁边。写下一层、插入分支、调整顺序时，都可以直接在图上完成。

在我自己的使用场景中，我将不再把「思维导图」作为独立 App 使用，而是把它集成到我现有的「资料包」App 中。[资料包 · Resource Pack 的 GitHub 仓库](https://github.com/Leo-chi/resource-pack)


## 主要功能

- **四向续写**　从文字节点的上、下、左、右任一空闲方向点箭头，自动连出一个空白文字框，沿用原文字的字号。
- **在连线上加分支**　选中向右的连线，直接向上或向下插入分支，已有内容随之让出空间。
- **整支移动与排版**　拖动一条分支，下面的子节点一起移动。删改后双击横线，可以重新整理分支间距。
- **局部文字排版**　选中几个字即可改字号。格式刷支持单次和连续使用，按 Esc 退出。
- **本地保存与导出**　保留可继续编辑的 `.drawio` 文件，支持自动保存及导出 PNG 和 PDF。
- **首页预览**　通过缩略图辨认导图。预览在后台生成，Dock 里只保留主窗口的应用图标。

## 下载与使用

在 [Releases](https://github.com/Leo-chi/mind-map/releases) 下载 DMG 或 ZIP。打开 DMG 或解压 ZIP 后，将「思维导图.app」移入「应用程序」。适用于 Apple 芯片 Mac，需 macOS 13 或更高版本。本构建使用临时签名，未经 Apple 公证。

## 项目来源

桌面端基于 [draw.io Desktop 32.5.5](https://github.com/jgraph/drawio-desktop/tree/v32.5.5)（GPL-3.0），编辑器基于 [draw.io](https://github.com/jgraph/drawio)（Apache-2.0）。感谢上游贡献者。我们独立维护首页、分支交互、自动排版和格式工具。

---

# Mind Map

**Start with a sentence and build out the map as your ideas take shape.**

We turned a general-purpose drawing application into an independent project dedicated to organizing ideas. Thumbnails on the home screen help you find files, and the canvas puts common controls beside nodes and connectors. Add a level, insert a branch or change the order directly on the map.

For my own use, I’ll stop using Mind Map as a standalone app and integrate it into my existing Resource Pack app. [Resource Pack on GitHub](https://github.com/Leo-chi/resource-pack)


## Key features

- **Expand in four directions** — Click an arrow on any free side of a text node, above, below, left or right. A connected blank text box appears with the same font size.
- **Add branches to a connector** — Select a rightward connector and insert a branch above or below it. Existing content shifts to make room.
- **Move and arrange whole branches** — Drag a branch to move its child nodes with it. After editing or deleting nodes, double-click a horizontal line to reset branch spacing.
- **Format selected text** — Select a few characters to change their font size. Use the format painter once or repeatedly, and press Esc to exit.
- **Save locally and export** — Keep editable `.drawio` files, save automatically and export to PNG and PDF.
- **Preview maps on the home screen** — Identify maps by their thumbnails. Previews are generated in the background, so only the main app icon appears in the Dock.

## Download and use

Download a DMG or ZIP from [Releases](https://github.com/Leo-chi/mind-map/releases). Open the DMG or extract the ZIP, then move `思维导图.app` to Applications. Requires a Mac with Apple silicon running macOS 13 or later. This build uses an ad hoc signature and has not been notarized by Apple.

## Project origins

The desktop app is based on [draw.io Desktop 32.5.5](https://github.com/jgraph/drawio-desktop/tree/v32.5.5) (GPL-3.0), and the editor is based on [draw.io](https://github.com/jgraph/drawio) (Apache-2.0). Thanks to the upstream contributors. We independently maintain the home screen, branch interactions, automatic layout and formatting tools.
