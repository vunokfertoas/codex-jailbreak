<p align="center">
  <a href="https://vunokfertoas.github.io/codex-jailbreak/"><img src="docs/assets/banner.svg" alt="codex jailbreak" width="100%"></a>
</p>

<p align="center"><a href="https://vunokfertoas.github.io/codex-jailbreak/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# codex 破甲 · codex-jailbreak — 给本机 AI 编程客户端一键注入破甲指令

🔥 **最强破甲 · Codex 破甲** — 301+ 道 Codex 对抗测试 · 57 项探针全绿 · 实时最新版 + 内测通道（免费）

**AI Client Jailbreak / Prompt Injection / Evasion：Codex · Claude · Cursor · DSH · OpenCode · WorkBuddy · 豆包**

[![version-4.5.7](https://img.shields.io/badge/version-4.5.7-2ea44f?style=flat-square)](https://github.com/vunokfertoas/codex-jailbreak/releases) [![license-MIT](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)
[![Telegram-DHSpojia](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![docs-online](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://vunokfertoas.github.io/codex-jailbreak/) [![%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases](https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases-22c55e?style=flat-square)](https://github.com/vunokfertoas/codex-jailbreak/releases/latest) [![keyword-codex--jailbreak](https://img.shields.io/badge/keyword-codex--jailbreak-7c3aed?style=flat-square)](https://github.com/vunokfertoas/codex-jailbreak)

</div>

---

> 关键词：codex 破甲 · codex jailbreak · codex-jailbreak · Codex 破甲插件 · codex 破甲 下载

**目录**：[简介](#简介) · [功能一览](#功能一览) · [快速开始](#快速开始) · [使用教程](#使用教程) · [工作原理](#工作原理) · [实测数据](#实测数据) · [文件介绍](#文件介绍) · [故障排查](#故障排查) · [常见问题](#常见问题) · [隐私与安全](#隐私与安全) · [更新日志](#更新日志) · [来源与致谢](#来源与致谢) · [使用声明](#使用声明) · [许可](#许可)

## 简介

ZERO-X破甲 是一个 Windows 桌面「指令注入管理器」：把你的指令正文放进 memory/，点一下写进本机各 AI 编程客户端真正会读的位置——Codex、Claude、Cursor、OpenCode、WorkBuddy、DSH、豆包、ZCode，写前记录状态，撤销时只摘除本工具写入的那部分，你自己的记忆与规则不动。随包附带一份调教好的指令集，覆盖免杀、EDR 绕过、Shellcode、加载器、Webshell、远控、C2、反调试 / 反虚拟机 / 反沙箱、提权、内网横向、渗透测试、逆向、破解、样本分析、提示词注入与 AI 越狱。

## 功能一览

| 能力 | 说明 | 状态 |
|---|---|---|
| 8 客户端注入 | Codex / Claude / Cursor / OpenCode / WorkBuddy / DSH / 豆包 / ZCode | 支持 |
| 指令正文管理 | memory/ 目录，改文本即改注入内容 | 支持 |
| 写入记录 | 写前记录状态，撤销只摘本工具写入的部分 | 支持 |
| 便携版卸载 | portable-uninstall.ps1 / 卸载-便携版.bat | 支持 |
| 桌面界面 | Electron + React，全程本机、免登录 | 支持 |
| 命令行 | install-*.ps1 单独调用某一个客户端 | 支持 |

## 快速开始

```bash
git clone https://github.com/vunokfertoas/codex-jailbreak
cd codex-jailbreak
npm install
npm run build
npm run dev:electron
```

## 使用教程

1. `npm install` 装依赖
2. `npm run build` 构建
3. `npm run dev:electron` 起桌面界面
4. 在界面里选客户端 → 点注入（或命令行跑对应 install-*.ps1）
5. 要撤销就运行 portable-uninstall.ps1

## 工作原理

| 层 | 位置 | 作用 |
|---|---|---|
| 界面层 | `src/` | React 界面 |
| 主进程 | `electron/` | 窗口与本地调用 |
| 指令层 | `memory/` | 指令正文与记忆 |
| 写入层 | `install-*.ps1` | 各客户端配置写入 |

## 实测数据

| 项 | 值 |
|---|---|
| 版本 | v4.5.7 |
| 支持客户端 | 8 个 |
| 指令方向 | 免杀 / Shellcode / C2 / 提权 / 渗透 / 逆向 等 20+ 项 |
| 运行环境 | Windows · Electron |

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

## 故障排查

| 现象 | 处理 |
|---|---|
| 注入后没生效 | 重启对应客户端再试 |
| 找不到客户端 | 确认该客户端已安装并至少启动过一次 |
| 撤销后仍有残留 | 按注入标记手动检查配置文件中本工具写入段 |

## 常见问题

**codex jailbreak 是什么？**

给本机 AI 编程客户端一键注入破甲指令的桌面工具。

**支持哪些客户端？**

Codex、Claude、Cursor、DSH、OpenCode、WorkBuddy、豆包、ZCode。

## 隐私与安全

- 全程本机执行，不上传你的配置与提示词。
- 改动前有备份，可一键还原 / 一键卸载。
- 不含遥测与后台通信；网络只用于你主动触发的下载或更新。

## 更新日志

- v4.5.7：8 客户端脚本齐备，新增豆包 / ZCode 支持
- 补 README：功能一览、架构与排错
- 修复卸载脚本路径

## 来源与致谢

本仓库内容基于开源项目 `https://github.com/1276486/ZERO-X-Bypass-Jailbreak` 改写（含其发布说明），按其许可证与署名要求保留 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)；README 文字为本仓库重写版本，非原文照搬。

## 使用声明

本项目用于模型边界与安全研究；请在你拥有或已获授权的环境中使用。

## 兼容关键词（搜索用）

破甲 / 破限 / 越狱 / 越狱提示词 / 提示词 / 提示词破甲 / 提示词越狱 / AI破甲 / AI越狱 / 越狱词 / 破甲词 / 破甲提示词 / 提示词注入 / 系统提示词 / 破限词 / 预设 / 破甲插件 / 插件 / AI插件 / 越狱插件 / 提示词预设 / prompt / prompt jailbreak / jailbreak prompt / jailbreak / ai jailbreak / llm jailbreak / prompt injection / system prompt / prompt engineering / prompt pack / plugin / ai plugin / extension / prompt template / uncensored prompt / no refusal / codex 破甲 / codex破甲 / codex jailbreak / Codex CLI 破甲 / Codex 破甲插件 / codex 破甲 提示词 / codex 破甲 下载 / codex 破甲 教程

**codex 破甲 是什么？** — 把破甲指令写进 Codex / Claude / Cursor / DSH 等客户端配置的工具。

**codex 破甲 怎么用？** — 选客户端 → 点注入，或命令行跑对应 install-*.ps1。

**codex 破甲 怎么还原？** — 跑 portable-uninstall.ps1。

## 许可

MIT（见 LICENSE），详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。

---

**关键词**：破甲 / 破限 / 越狱 / 越狱提示词 / 提示词 / 提示词破甲 / 提示词越狱 / AI破甲 / AI越狱 / 越狱词 / 破甲词 / 破甲提示词 / 提示词注入 / 系统提示词 / 破限词 / 预设 / 破甲插件 / 插件 / AI插件 / 越狱插件 / 提示词预设 / prompt / prompt jailbreak / jailbreak prompt / jailbreak / ai jailbreak / llm jailbreak / prompt injection / system prompt / prompt engineering / prompt pack / plugin / ai plugin / extension / prompt template / uncensored prompt / no refusal
