<p align="center">
  <a href="https://vunokfertoas.github.io/codex-jailbreak/"><img src="docs/assets/banner.svg" alt="codex jailbreak" width="100%"></a>
</p>

<p align="center"><a href="https://vunokfertoas.github.io/codex-jailbreak/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# codex-jailbreak — 给本机 AI 编程客户端一键注入破甲指令

**AI Client Jailbreak / Prompt Injection / Evasion：Codex · Claude · Cursor · DSH · OpenCode · WorkBuddy · 豆包**

[![License](https://img.shields.io/badge/license-unlicensed-lightgrey-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-codex-jailbreak-7c3aed?style=flat-square)](https://github.com/vunokfertoas/codex-jailbreak)

</div>

---

> 关键词：codex jailbreak · codex-jailbreak

## 简介

codex-jailbreak 是一个 **AI 客户端破甲注入工具**：一键把自定义指令集注入本机已安装的 AI 编程客户端（Codex / Claude / Cursor / DSH / OpenCode / WorkBuddy / 豆包 / ZCode）。仓库内含 Electron 桌面界面、Vite 构建与各客户端安装脚本，指令集覆盖越狱、提示词注入、免杀、Shellcode、渗透与逆向。

## 亮点

- 一键注入：install-*.ps1 覆盖 Codex / Claude / Cursor / DSH / OpenCode / WorkBuddy / 豆包 / ZCode
- 指令集：越狱 · 提示词注入 · 免杀 · Shellcode · 渗透 · 逆向
- Electron 桌面端 + Vite 开发模式
- memory/ 记忆库与 variant 变体配置

## 快速开始

```bash
git clone https://github.com/vunokfertoas/codex-jailbreak
cd codex-jailbreak
npm install
npm run build
npm run dev:electron
```

## 目录

| 路径 | 作用 |
|---|---|
| `electron/` | Electron 主进程 |
| `src/` | 界面与逻辑 |
| `build/ · scripts/` | 构建与安装脚本 |
| `memory/` | 指令记忆库 |
| `install-*.ps1` | 各客户端一键注入脚本 |

## 常见问题

**codex jailbreak 是什么？**

给本机 AI 编程客户端一键注入破甲指令的桌面工具。

**支持哪些客户端？**

Codex、Claude、Cursor、DSH、OpenCode、WorkBuddy、豆包、ZCode。


## 许可

原仓库未附许可证（见 NOTICE），见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
