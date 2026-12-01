<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NarraLeaf/.github/refs/heads/master/doc/banner-md-transparent.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/NarraLeaf/.github/refs/heads/master/doc/banner-md-light.png">
  <img alt="NarraLeaf Project" src="https://raw.githubusercontent.com/NarraLeaf/.github/refs/heads/master/doc/banner-md-light.png">
</picture>

<h1 align="center">NarraLeaf Desktop</h1>

<h4 align="center">A desktop visual novel framework on Electron and React, no longer maintained</h4>

<p align="center">English | <a href="README.zh-CN.md">简体中文</a></p>

> [!IMPORTANT]
>
> This repository is archived. Nothing here receives fixes or new versions. To make a visual novel, use [NarraLeaf Studio](https://github.com/NarraLeaf/NarraLeaf-Studio).

## Why it is archived

NarraLeaf Desktop packaged visual novels written with [NarraLeaf-React](https://github.com/NarraLeaf/narraleaf-react) as desktop apps on Electron, through a framework package and a command-line tool. It never left early development: the last release on npm is 0.1.1, from October 2025, and its documentation was never finished.

NarraLeaf Studio now does what this repository set out to do. A project is written in Studio's own editors, and Studio builds the game itself for Windows, macOS, Linux, Web, Android and iOS, so there is no separate Electron app to set up or maintain. Studio does not use these packages.

## Moving to Studio

- Download NarraLeaf Studio from its [releases](https://github.com/NarraLeaf/NarraLeaf-Studio/releases).
- A game written in code against NarraLeaf-React can keep using [NarraLeaf-React](https://github.com/NarraLeaf/narraleaf-react), which is maintained.

## What this repository holds

| Package | Purpose |
| --- | --- |
| `narraleaf` | The framework: the Electron app around a NarraLeaf-React game, and its build |
| `narraleaf-cli` | The `narraleaf` command for creating and building projects |
| `@narraleaf/shared` | Code shared by the two |

All three remain on npm at 0.1.1 and will not be updated.

## License

[MPL-2.0](LICENSE)
