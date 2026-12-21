<div align="center">

<img src="./docs/assets/icon.svg" alt="BobWordbook Icon" width="112" height="112" />

# BobWordbook

**AI English learning & local JSONL wordbook plugin for macOS Bob.**

AIHubMix HTTPS or Local Codex CLI (ChatGPT Login) · Native Bob Dictionary UI · Schema v3 Validated Persistence

<p>
  <a href="https://lushan.tech/BobWordbook/">
    <img src="https://img.shields.io/badge/Live_Playground-Try_in_Browser-10b981?style=for-the-badge&logo=safari&logoColor=white" alt="Live Interactive Playground" />
  </a>
  <a href="https://github.com/LuShan123888/BobWordbook/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/LuShan123888/BobWordbook/ci.yml?style=for-the-badge&label=CI" alt="CI" />
  </a>
  <a href="https://github.com/LuShan123888/BobWordbook/releases">
    <img src="https://img.shields.io/github/v/release/LuShan123888/BobWordbook?style=for-the-badge&color=0284c7" alt="Latest Release" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/macOS-13%2B_(Universal)-0f172a?style=flat-square&logo=apple" alt="macOS 13+" />
  <img src="https://img.shields.io/badge/Go-1.22-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go 1.22" />
  <img src="https://img.shields.io/badge/Bob-1.8.0%2B-10b981?style=flat-square" alt="Bob 1.8+" />
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-94a3b8?style=flat-square" alt="MIT License" />
  </a>
</p>

**[🌐 Interactive Web Playground](https://lushan.tech/BobWordbook/)** · **English** · **[简体中文](./README.zh-CN.md)**

</div>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/hero-light.svg" />
  <img alt="BobWordbook Native Dictionary & Local JSONL Wordbook" src="./docs/assets/hero-dark.svg" width="100%" />
</picture>

<br />

## Features

- **Dual Translation Engine** — Choose between **AIHubMix** (`gpt-4o-mini` or any model ID) or **Local Codex CLI** (reuses your existing ChatGPT login with **zero extra API key**). Both support independent reasoning effort controls; Local Codex also supports `Standard` / `Fast` speed tiers.
- **One Service for Lookup & Persistence** — Translates and appends validated English entries to a local JSONL file (`~/Downloads/bob-wordbook.jsonl` by default) without reading Bob's internal database.
- **Native Bob Dictionary UI + Live Streaming** — Single English words render cleanly in Bob's native dictionary view (phonetics, parts of speech, core meaning, example), while full structured metadata (collocations, examples) is stored in JSONL. Phrases and sentences stream continuously from the first real token.
- **Strict Validation & English-Only Storage** — Non-English queries translate normally without polluting your English wordbook. Truncated or malformed model responses are rejected instead of saving partial records. Persistence failures keep the translation visible and surface an explicit warning.
- **Localhost-Only Security Boundary** — The Go helper binds exclusively to `127.0.0.1:19820`, never sees AIHubMix API keys or copies Codex credentials, and runs Local Codex inside ephemeral read-only sandboxes with shell/browser/MCP/plugins disabled.
- **Production Packaging** — Ships Universal Binary (`arm64`/`amd64`) Releases, `SHA256SUMS`, macOS `LaunchAgent` installer/uninstaller, Bob auto-update `appcast.json`, and full Go/Node CI.

---

## Architecture

<img src="./docs/assets/architecture.svg" alt="BobWordbook Local Architecture" width="100%" />

---

## Installation

### Option 1: From GitHub Releases (Recommended)

**Requirements:** macOS 13+, Bob 1.8.0+

1. Download `bob-wordbook-v<version>-darwin-universal.tar.gz` and `SHA256SUMS` from [Releases](https://github.com/LuShan123888/BobWordbook/releases).
2. Verify checksum, extract, and install the helper:

```bash
shasum -a 256 -c SHA256SUMS
tar -xzf bob-wordbook-v<version>-darwin-universal.tar.gz
cd bob-wordbook-v<version>
bash install.sh
```

3. Double-click the `.bobplugin` file in the same directory.
4. In Bob (`Settings → Services → Text Translation`), enable **英语学习与单词本**, pick **AIHubMix** or **Local Codex**, and configure your model/options.

### Option 2: Build from Source

Requires Go 1.22, Node.js 24, and Python 3:

```bash
git clone https://github.com/LuShan123888/BobWordbook.git
cd BobWordbook
make check
make build
make plugin
bash scripts/install.sh bin/bob-wordbook-helper
```

Then double-click `dist/bob-wordbook-v3.4.1.bobplugin`.

---

## Configuration & Local Codex Setup

| Setting | Default | Description |
| :--- | :--- | :--- |
| **Provider** | `AIHubMix` | `AIHubMix` (direct HTTPS) or `Local Codex` (ChatGPT login via helper) |
| **AIHubMix Model / Effort** | `gpt-4o-mini` / `auto` | Supports `auto`, `none`, `minimal`, `low`, `medium`, `high`, `xhigh` |
| **Codex Model / Effort / Tier** | `gpt-5.6-luna` / `none` / `standard` | `none` gives lowest latency; supports `low`–`max` and `Fast` tier |
| **System Prompt** | Built-in | Optional override supporting `$query.text`, `$query.detectFromLang`, `$query.detectToLang` |
| **JSONL Output Path** | `~/Downloads/bob-wordbook.jsonl` | Absolute or `~/` path ending in `.jsonl` |

For **Local Codex**, install [Codex CLI](https://developers.openai.com/codex/cli) and sign in once:

```bash
codex login
codex login status
```

The helper automatically pre-warms and reuses a resident Codex App Server while isolating each lookup in an ephemeral read-only temporary directory and thread.

---

## Schema v3 JSONL Format

```json
{"schema_version":3,"text":"translation","kind":"word","content":{"word":"translation","phonetics":[{"type":"us","value":"trænzˈleɪʃən"}],"parts":[{"part":"n.","means":["翻译","译文"]}],"collocations":[{"text":"Chinese translation","meaning":"中文译文"}],"examples":[{"text":"Please send me the translation.","translation":"请把译文发给我。"}]},"source_language":"en","target_language":"zh-Hans","provider":"aihubmix","model":"gpt-4o-mini","created_at":"2026-08-22T12:30:00+08:00"}
```

Legacy schema v1/v2 records remain valid, and the helper retains `/v1/entries` and `/v2/entries` compatibility endpoints.

---

## Diagnostics & Uninstall

```bash
# Verify helper health & version
curl --fail http://127.0.0.1:19820/healthz
~/.local/bin/bob-wordbook-helper -version
tail -n 100 ~/Library/Logs/bob-wordbook/stderr.log

# Uninstall helper (preserves your JSONL wordbook)
bash ~/.local/share/bob-wordbook/uninstall.sh
```

---

## Docs & License

- [Design & Data Contract](./DESIGN.md) · [Changelog](./CHANGELOG.md) · [Contributing](./CONTRIBUTING.md) · [Security Policy](./SECURITY.md)
- Released under the [MIT License](./LICENSE) © Cian Lu
