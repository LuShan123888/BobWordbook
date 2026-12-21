<div align="center">

<img src="./docs/assets/icon.svg" alt="BobWordbook Icon" width="112" height="112" />

# BobWordbook

**面向英语学习的 macOS Bob 翻译与本地 JSONL 单词本插件**

AIHubMix 直连 / 本地 Codex CLI（ChatGPT 登录免 Key）· Bob 原生词典渲染 · Schema v3 严格校验持久化

<p>
  <a href="https://lushan.tech/BobWordbook/">
    <img src="https://img.shields.io/badge/在线交互体验-打开_GitHub_Pages-10b981?style=for-the-badge&logo=safari&logoColor=white" alt="在线交互体验" />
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

**[🌐 在线交互体验页](https://lushan.tech/BobWordbook/)** · **[English](./README.md)** · **简体中文**

</div>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/hero-light.svg" />
  <img alt="BobWordbook 原生词典与本地 JSONL 单词本" src="./docs/assets/hero-dark.svg" width="100%" />
</picture>

<br />

## 特性

- **双引擎支持**：可选 **AIHubMix** 或 **本地 Codex**；本地 Codex 直接使用 ChatGPT 账号登录，无需额外配置 AIHubMix API Key。
- **独立思考深度与速度档位**：AIHubMix 和本地 Codex 均可独立配置思考深度；本地 Codex 还支持 `Standard` / `Fast` 速度模式。
- **单服务一体化**：单个 Bob 服务同时完成翻译和本地单词本持久化，不读取 Bob 内部数据库。
- **Bob 原生词典 + 流式阅读**：英文单词使用 Bob 原生词典界面展示音标、核心释义和例句，更多结构化学习内容保存在 JSONL 中；短语和句子从首段真实文本开始流式输出。
- **严格校验不污染词库**：中文等非英文输入正常翻译但不入库；只有完整且通过校验的模型结果才会保存，截断或无效结果绝不落盘；保存失败时保留译文并显示明确警告。
- **本地回环隔离**：Go helper 只监听 `127.0.0.1:19820`，不接收或保存 AIHubMix API Key，也不读取或复制 Codex 认证文件；提供 LaunchAgent 安装器、Universal Binary Release、自动更新 `appcast.json` 和 CI。

---

## 工作方式

<img src="./docs/assets/architecture.svg" alt="BobWordbook 本地架构图" width="100%" />

AIHubMix API Key 仅由 Bob 插件直发给 AIHubMix；Codex 登录由 CLI 自己管理。JSONL 不保存密钥、登录凭据或 System Prompt。

---

## 安装

### 从 Release 安装（推荐）

系统要求：macOS 13+、Bob 1.8.0+。

1. 从 [Releases](https://github.com/LuShan123888/BobWordbook/releases) 下载 `bob-wordbook-v<version>-darwin-universal.tar.gz` 和 `SHA256SUMS`。
2. 核对校验和、解压并安装 helper：

```bash
shasum -a 256 -c SHA256SUMS
tar -xzf bob-wordbook-v<version>-darwin-universal.tar.gz
cd bob-wordbook-v<version>
bash install.sh
```

3. 双击同一目录中的 `.bobplugin` 文件。
4. 在 Bob「设置 → 服务 → 文本翻译」中添加并启用「英语学习与单词本」，选择 AIHubMix 或本地 Codex 并填写配置（建议关闭旧版重复服务）。

安装器会写入：
- helper：`~/.local/bin/bob-wordbook-helper`
- LaunchAgent：`~/Library/LaunchAgents/com.cian.bob-wordbook-helper.plist`
- 卸载器：`~/.local/share/bob-wordbook/uninstall.sh`
- 日志：`~/Library/Logs/bob-wordbook/`

> Release helper 使用临时签名，尚未经过 Apple Developer ID 公证。如果 macOS 阻止运行，请直接从源码构建。

### 从源码安装

需要 Go 1.22、Node.js 24 和 Python 3：

```bash
git clone https://github.com/LuShan123888/BobWordbook.git
cd BobWordbook
make check
make build
make plugin
bash scripts/install.sh bin/bob-wordbook-helper
```

然后双击 `dist/bob-wordbook-v3.4.1.bobplugin`。

---

## 配置与本地 Codex

- **翻译服务**：默认 AIHubMix，也可选择本地 Codex。
- **AIHubMix 模型 / 思考深度**：默认 `gpt-4o-mini` / `auto`（支持 `none`、`minimal`、`low`、`medium`、`high`、`xhigh`）。
- **Codex 模型 / 思考深度 / 速度模式**：默认 `gpt-5.6-luna` / `none` / `standard`（优先质量可用 `gpt-5.6-terra`，复杂语法分析可选 `low`–`max`）。
- **System Prompt**：可选，支持 `$query.text`、`$query.detectFromLang`、`$query.detectToLang`。
- **JSONL 文件路径**：默认 `~/Downloads/bob-wordbook.jsonl`（须为绝对路径或 `~/` 开头并以 `.jsonl` 结尾）。

本地 Codex 模式先安装 [Codex CLI](https://developers.openai.com/codex/cli) 并登录：

```bash
codex login
codex login status
```

helper 会自动预热并复用一个 Codex App Server；每次翻译仍创建独立临时目录和临时线程，使用只读沙箱并禁用 Shell、浏览器、Apps、MCP、Hooks、Plugins、技能搜索、图片生成及多 Agent 工具。

---

## JSONL 数据（Schema v3）

```json
{"schema_version":3,"text":"translation","kind":"word","content":{"word":"translation","phonetics":[{"type":"us","value":"trænzˈleɪʃən"}],"parts":[{"part":"n.","means":["翻译","译文"]}],"collocations":[{"text":"Chinese translation","meaning":"中文译文"}],"examples":[{"text":"Please send me the translation.","translation":"请把译文发给我。"}]},"source_language":"en","target_language":"zh-Hans","provider":"aihubmix","model":"gpt-4o-mini","created_at":"2026-08-22T12:30:00+08:00"}
```

短语和句子的 `content.text` 保存完整纯文本学习结果；旧版 schema v1/v2 记录仍然有效，helper 继续保留 `/v1/entries` 和 `/v2/entries` 兼容接口。

---

## 升级、卸载与排查

```bash
# 健康检查与日志
curl --fail http://127.0.0.1:19820/healthz
~/.local/bin/bob-wordbook-helper -version
launchctl print gui/$(id -u)/com.cian.bob-wordbook-helper
tail -n 100 ~/Library/Logs/bob-wordbook/stderr.log

# 卸载 helper（不删除 JSONL 单词本）
bash ~/.local/share/bob-wordbook/uninstall.sh
```

升级时须同时运行新 Release 中的 `install.sh` 并安装新的 `.bobplugin`。

---

## 更多文档与协议

- [设计与数据契约](./DESIGN.md) · [变更记录](./CHANGELOG.md) · [贡献指南](./CONTRIBUTING.md) · [安全政策](./SECURITY.md)
- [MIT License](./LICENSE) © Cian Lu
