<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NarraLeaf/.github/refs/heads/master/doc/banner-md-transparent.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/NarraLeaf/.github/refs/heads/master/doc/banner-md-light.png">
  <img alt="NarraLeaf Project" src="https://raw.githubusercontent.com/NarraLeaf/.github/refs/heads/master/doc/banner-md-light.png">
</picture>

<h1 align="center">NarraLeaf Desktop</h1>

<h4 align="center">基于 Electron 与 React 的桌面视觉小说框架，已停止维护</h4>

<p align="center"><a href="README.md">English</a> | 简体中文</p>

> [!IMPORTANT]
>
> 本仓库已存档，不再提供修复或新版本。制作视觉小说请使用 [NarraLeaf Studio](https://github.com/NarraLeaf/NarraLeaf-Studio)

## 存档原因

NarraLeaf Desktop 通过一个框架包和一个命令行工具，将使用 [NarraLeaf-React](https://github.com/NarraLeaf/narraleaf-react) 编写的视觉小说打包为基于 Electron 的桌面应用。该项目始终处于早期开发阶段：npm 上的最后一个版本是 2025 年 10 月发布的 0.1.1，文档也未完成

NarraLeaf Studio 已经实现了本仓库的目标。项目在 Studio 自身的编辑器中编写，由 Studio 直接构建 Windows、macOS、Linux、Web、Android 与 iOS 版本的游戏，无需另行搭建和维护 Electron 应用。Studio 不使用本仓库中的任何包

## 迁移到 Studio

- 从 [Releases](https://github.com/NarraLeaf/NarraLeaf-Studio/releases) 下载 NarraLeaf Studio
- 直接基于 NarraLeaf-React 编写代码的游戏，可以继续使用仍在维护的 [NarraLeaf-React](https://github.com/NarraLeaf/narraleaf-react)

## 仓库内容

| 包 | 用途 |
| --- | --- |
| `narraleaf` | 框架本体：包裹 NarraLeaf-React 游戏的 Electron 应用及其构建 |
| `narraleaf-cli` | 用于创建和构建项目的 `narraleaf` 命令 |
| `@narraleaf/shared` | 上述两个包共用的代码 |

这三个包仍保留在 npm 上，版本为 0.1.1，今后不再更新

## 许可证

[MPL-2.0](LICENSE)
