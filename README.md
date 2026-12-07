# 蒲公英 (PGYER) Agent Skill

[![skills.sh](https://skills.sh/b/PGYER/pgyer-skill)](https://skills.sh/PGYER/pgyer-skill)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> 蒲公英官方 Agent Skill —— 让 AI 帮你做 App 内测分发。支持 Claude Code、Cursor、Windsurf、Codex、OpenCode 等 50+ AI agent。

[English version below](#english)

## 这是什么

[蒲公英](https://www.pgyer.com) 是国内最常用的 iOS / Android / HarmonyOS 内测分发平台。
本 skill 让你的 AI agent 自动处理蒲公英相关任务：上传安装包并把这一版的安装链接交给你、
查询应用信息和历史版本、生成 CI/CD 模板（包括每个 Pull Request 自动出包并在 PR 里留下安装链接）等。

它**不重复造轮子**：已安装蒲公英官方 MCP 服务器时直接调用；否则使用
[蒲公英命令行工具](https://github.com/PGYER/pgyer-cli)（`npx -y @pgyer/cli`），
或蒲公英官方开源的 shell 脚本和 API。

## 安装

### 推荐方式：通过 `skills` CLI

[`skills`](https://github.com/vercel-labs/skills) 是开放 agent skill 生态的官方 CLI，支持 Claude Code、Cursor、Windsurf、Codex、OpenCode、Gemini 等 50+ 个 agent。

```bash
# 安装到当前项目（与代码一起 commit，团队共用）
npx skills add PGYER/pgyer-skill

# 安装到全局（你的所有项目都能用）
npx skills add PGYER/pgyer-skill -g

# 指定目标 agent（不指定时会自动检测当前环境）
npx skills add PGYER/pgyer-skill -g -a claude-code
npx skills add PGYER/pgyer-skill -g -a cursor
npx skills add PGYER/pgyer-skill -g -a codex
```

### 备选：手动安装（不想用 npx 的话）

```bash
git clone https://github.com/PGYER/pgyer-skill.git
cd pgyer-skill
./install.sh        # 安装到 ~/.claude/skills/pgyer（仅 Claude Code）
```

或直接复制整个目录到目标 agent 对应的 skills 路径。

## 配置 API Key

**方式 1：浏览器登录（推荐用于个人电脑）**

```bash
npx -y @pgyer/cli@latest auth login
```

登录蒲公英后，API Key 会保存在本机，MCP 服务器、命令行工具和自带脚本都能读取。也可以交给 Agent：安装 Skill 后，Agent 会检查登录，需要时自己运行这条命令（命令行工具 0.3.3 起支持），您只需在打开的浏览器中登录。账户还没有 API Key 时，请先在 [蒲公英 API 页面](https://www.pgyer.com/account/api) 生成。

也可以在 [蒲公英 API 页面](https://www.pgyer.com/account/api) 创建 API Key 后手动配置。
给 AI agent 或 CI 使用时，建议单独创建一个「CI 上传」类型的 Key：它只能上传和查询，可以随时单独作废。

**方式 2：环境变量（推荐用于 CI）**

```bash
export PGYER_API_KEY=<你的 key>
```

**方式 3：本地配置文件（没有浏览器的远程机器）**

写入命令行工具的配置文件，MCP、命令行工具和自带脚本都能读取。以下命令在 bash 中运行，输入 Key 时不会显示，也不会留在命令历史里：

```bash
mkdir -p ~/.config/pgyer && chmod 700 ~/.config/pgyer
( umask 077; read -rsp 'PGYER API key: ' k; echo
  [ -n "$k" ] && printf '{"apiKey":"%s"}\n' "$k" > ~/.config/pgyer/config.json || echo 'No key entered' )
```

旧版 skill 写入的 `~/.pgyer/config` 仍然有效：agent 会读取其中的 Key 并交给上传工具。

## 可选：安装官方 MCP Server

skill 在 MCP 服务器存在时优先调用它：上传时可以设置全部选项，并直接拿到这一版的安装链接。
MCP 服务器包含在蒲公英命令行工具中，需要 Node.js 20.19 或更高版本。常见 agent 的安装命令：

```bash
# 先登录一次（见上文「配置 API Key」），MCP 配置里就不用写 Key
# Claude Code
claude mcp add --scope user pgyer -- npx -y @pgyer/cli mcp

# Codex CLI（上传大文件时，在 ~/.codex/config.toml 的 [mcp_servers.pgyer] 下设置 tool_timeout_sec = 900）
codex mcp add pgyer -- npx -y @pgyer/cli mcp
```

不要把 API Key 写进项目里的配置文件，容易被提交到代码仓库。

已经用 `npx -y pgyer-mcp-server` 配置的可以继续使用（2.x 版本启动的是同一个服务器）。
其他 agent（VS Code / Cursor / Windsurf / Cline / Continue 等）的 MCP 配置方法见
[`docs/use-with-other-agents.md`](docs/use-with-other-agents.md)。

## 使用示例

配好之后，直接对你的 AI agent 说话即可：

- 「打个包传到蒲公英，把安装链接发我」
- 「把 `build/release/app.apk` 上传到蒲公英，设成密码安装」
- 「我蒲公英上有哪些应用？」
- 「查一下短链 `zhinengshouced` 这个应用的最新版本」
- 「给我的 Android 项目加一个发布到蒲公英的 GitHub Action」
- 「每个 Pull Request 都自动出一个测试包，把安装链接贴在 PR 里」

agent 会自动选择 MCP、命令行工具或 shell 脚本，把这一版的安装链接放在最前面，再附上版本号、二维码和安装方式。
你不在电脑前时也能直接在手机上点开安装。

## 目录结构

```
pgyer-skill/
├── SKILL.md                  # skill 主体（agent 启动时读取）
├── references/
│   ├── mcp-tools.md          # MCP 工具参数与返回字段
│   ├── cli.md                # 命令行工具的命令、参数与 --json 字段
│   ├── api-cheatsheet.md     # 蒲公英 HTTP API 速查
│   └── troubleshooting.md    # 常见错误码、网络问题、排查思路
├── scripts/
│   ├── pgyer_upload.sh       # 官方上传脚本（含署名，来自 upload-app-api-example）
│   ├── UPSTREAM-README.md
│   └── README.md
├── examples/                # CI/CD 模板，按平台 × OS 组织
│   ├── github-actions/
│   │   ├── android.yml
│   │   ├── android-pr.yml   # 每个 Pull Request 出包并在 PR 里留下安装链接
│   │   ├── ios.yml
│   │   └── harmony.yml
│   ├── gitlab-ci/
│   │   ├── android.yml
│   │   └── ios.yml
│   └── fastlane/
│       └── README.md        # 指向官方 fastlane-plugin-pgyer
├── docs/
│   └── use-with-other-agents.md  # 在 Cursor / Windsurf / Codex 等其他 agent 中使用
├── tests/
│   └── scenarios.md         # 路由回归测试（修改 SKILL.md / references/ 后跑一次）
├── install.sh               # 备选安装脚本（仅 Claude Code；推荐用 npx skills add）
└── README.md (this file)
```

## 反馈与贡献

- 问题报告：https://github.com/PGYER/pgyer-skill/issues
- 改了 `SKILL.md` / `references/`？请跑一遍 [`tests/scenarios.md`](tests/scenarios.md) 里的路由回归测试，确保没破坏决策逻辑。
- 相关项目：
  - https://github.com/PGYER/pgyer-cli（命令行工具与 MCP 服务器）
  - https://github.com/PGYER/upload-app-api-example
  - https://github.com/PGYER/pgyer-upload-app-action

---

<a id="english"></a>

## English

Official PGYER (蒲公英) **Agent Skill** for iOS / Android / HarmonyOS beta
distribution. Works with Claude Code, Cursor, Windsurf, Codex CLI, OpenCode,
Gemini, and 50+ other AI agents via the open
[`skills`](https://github.com/vercel-labs/skills) CLI. Uses PGYER's official
MCP server when installed, otherwise the
[PGYER CLI](https://github.com/PGYER/pgyer-cli) (`npx -y @pgyer/cli`) or
PGYER's official upload script. After an upload, the agent hands you the
install link of that exact build, which you can open on your phone. It also
writes CI templates, including one that builds every pull request and
comments the install link on it.

### Quick start

```bash
# Install via the open skills CLI (recommended — works for 50+ agents)
npx skills add PGYER/pgyer-skill -g

# Sign in once (saves the API key on this computer). Your agent can also
# run this for you after installing the skill; you only sign in in the browser.
npx -y @pgyer/cli@latest auth login
# or set a key from https://www.pgyer.com/account/api
export PGYER_API_KEY=<your key>

# Optional: the MCP server (Node.js 20.19+); it reads the saved login
claude mcp add --scope user pgyer -- npx -y @pgyer/cli mcp
```

Then ask your agent things like *"Build it, upload to PGYER and send me
the install link"*, *"List my PGYER apps"* or *"Build every pull request
and post the install link on it"*. For agents and CI, a separate key with
the "CI upload" preset is best: it can only upload and read results.

### Using this skill in other AI agents

`npx skills add` covers most agents out of the box. For deeper guidance
(per-tool MCP config locations, custom Anthropic Agent SDK setups, manual
installs without the CLI), see
[`docs/use-with-other-agents.md`](docs/use-with-other-agents.md).

### License

MIT (the bundled `scripts/pgyer_upload.sh` retains its upstream license terms
from [`PGYER/upload-app-api-example`](https://github.com/PGYER/upload-app-api-example)).
