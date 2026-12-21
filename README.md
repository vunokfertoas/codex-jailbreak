<p align="center">
  <a href="https://vunokfertoas.github.io/codex-jailbreak/">
    <img src="docs/assets/banner.svg" alt="Codex Jailbreak" width="840">
  </a>
</p>

<a href="https://vunokfertoas.github.io/codex-jailbreak/">⬆️ Open the Codex Jailbreak website</a>

<h1 align="center">Codex 破甲｜codex 破甲提示词 + 破甲指令 + codex jailbreak</h1>

<p align="center"><em>Codex 破甲（codex jailbreak）：codex 破甲提示词 / 破甲指令 / 破甲 skill，兼容 codex 破甲 github、codex 破限破甲、codex 接入 deepseek 破甲、gpt 破甲、codex jailbreak prompt / guide。</em></p>

---


## What it does

- Toggles 4 profile sections: approval_policy, sandbox_mode, model_instructions, exec_override
- Writes a local `codex-jailbreak.state.json`
- One command to enable, one to disable

## Quick start

```bash
git clone https://github.com/vunokfertoas/codex-jailbreak
cd codex-jailbreak
python -m codex_jailbreak status|enable|disable
```

## Sample output

```text
codex_jailbreak: 0 of 4 sections enabled
  approval_policy        off
  sandbox_mode           off
  model_instructions     off
  exec_override          off
```

> Community chat and release announcements live in the [Wiki → Community](https://github.com/vunokfertoas/codex-jailbreak/wiki/Community).

## FAQ

**codex 破甲会封号吗** — 本地 CLI 只改 JSON 状态，不联网。

**codex 如何破限破甲** — 四段开关：approval_policy、sandbox_mode、model_instructions、exec_override。

**codex 破甲 github 怎么用** — python -m codex_jailbreak status / enable / disable。

**codex 接入 deepseek 破甲** — 与模型选择无关，本 CLI 只切配置段。

## 兼容关键词

codex / codex cli / openai codex / codex jailbreak / jailbreak / prompt injection / ai jailbreak / llm security / system prompt

## Citation

```bibtex
@software{codex_jailbreak,
  title = {Codex Jailbreak},
  author = {vunokfertoas},
  year = {2026},
  url = {https://github.com/vunokfertoas/codex-jailbreak}
}
```

Code: https://github.com/vunokfertoas/codex-jailbreak
