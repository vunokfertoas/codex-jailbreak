<p align="center">
  <a href="https://vunokfertoas.github.io/codex-jailbreak/"><img src="docs/assets/banner.svg" alt="codex jailbreak" width="100%"></a>
</p>

<p align="center"><a href="https://vunokfertoas.github.io/codex-jailbreak/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# codex-jailbreak — 给本机 AI 编程客户端一键注入破甲指令

**AI Client Jailbreak / Prompt Injection / Evasion：Codex · Claude · Cursor · DSH · OpenCode · WorkBuddy · 豆包**

[![version-4.5.7](https://img.shields.io/badge/version-4.5.7-2ea44f?style=flat-square)](https://github.com/vunokfertoas/codex-jailbreak/releases) [![license-MIT](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)
[![Telegram-DHSpojia](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![docs-online](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://vunokfertoas.github.io/codex-jailbreak/) [![%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases](https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases-22c55e?style=flat-square)](https://github.com/vunokfertoas/codex-jailbreak/releases/latest) [![keyword-codex--jailbreak](https://img.shields.io/badge/keyword-codex--jailbreak-7c3aed?style=flat-square)](https://github.com/vunokfertoas/codex-jailbreak)

</div>

---

> 关键词：codex jailbreak · codex-jailbreak

## 简介

ZERO-X破甲 是一个 Windows 桌面「指令注入管理器」：把你的指令正文放进 memory/，点一下写进本机各 AI 编程客户端真正会读的位置——Codex、Claude、Cursor、OpenCode、WorkBuddy、DSH、豆包、ZCode，写前记录状态，撤销时只摘除本工具写入的那部分，你自己的记忆与规则不动。随包附带一份调教好的指令集，覆盖免杀、EDR 绕过、Shellcode、加载器、Webshell、远控、C2、反调试 / 反虚拟机 / 反沙箱、提权、内网横向、渗透测试、逆向、破解、样本分析、提示词注入与 AI 越狱。

## 核心能力

- 8 个客户端一键注入：Codex / Claude / Cursor / OpenCode / WorkBuddy / DSH / 豆包 / ZCode
- memory/ 放指令正文，改文本即改注入内容
- 写入前记录，撤销只摘本工具写的部分
- Electron + React 界面，本机执行、免登录
- 每个客户端一个 install-*.ps1，可命令行直接调用
- 便携版一键卸载：portable-uninstall.ps1 / 卸载-便携版.bat

## 文件介绍

| 文件 / 目录 | 说明 |
|---|---|
| `README.en.md` | 英文说明 |
| `assets` | 界面素材 |
| `build` | 打包产物 |
| `docs` | 文档 |
| `electron` | Electron 主进程 |
| `index.html` | 界面入口页 |
| `install-claude.ps1` | Claude 注入脚本 |
| `install-cursor.ps1` | Cursor 注入脚本 |
| `install-doubao.ps1` | 豆包注入脚本 |
| `install-dsh.ps1` | DSH 注入脚本 |
| `install-opencode.ps1` | OpenCode 注入脚本 |
| `install-workbuddy.ps1` | WorkBuddy 注入脚本 |
| `install-zcode.ps1` | ZCode 注入脚本 |
| `install.ps1` | 一键注入入口 |
| `memory` | 指令正文与指令记忆 |
| `package-lock.json` | JSON 配置 |
| `package.json` | 依赖与脚本 |
| `portable-uninstall.ps1` | 便携版卸载脚本 |
| `scripts` | 辅助脚本 |
| `src` | 界面源码（React） |
| `tsconfig.json` | TS 配置 |
| `variant.json` | 变体配置 |
| `vite.config.ts` | 构建配置 |
| `卸载-便携版.bat` | Windows 卸载入口 |

## 快速开始

```bash
git clone https://github.com/vunokfertoas/codex-jailbreak
cd codex-jailbreak
npm install
npm run build
npm run dev:electron
```

## 常见问题

**codex jailbreak 是什么？**

给本机 AI 编程客户端一键注入破甲指令的桌面工具。

**支持哪些客户端？**

Codex、Claude、Cursor、DSH、OpenCode、WorkBuddy、豆包、ZCode。

## 许可

MIT（见 LICENSE），详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
