# ourvestiges

**Recovery-first continuity guidance for AI-assisted work.**

`ourvestiges` helps a person make their work easy and safe to take over after an account change, a new computer, accidental loss, or a handoff to someone they trust. It is a Codex-first skill with a provider-neutral core and a Simple mode for people who do not want to learn command lines or backup terminology.

It is a guide, not a cloud backup product. This public repository contains no user data, no keys, no credentials, and no executable upload automation.

Read [PRINCIPLES.md](PRINCIPLES.md) first.

## What it gives you

- A plain-language, one-decision-at-a-time recovery setup.
- Selectable assets, priorities, recovery modes, and backup frequency.
- A local-first fast handover path and an optional lost-computer recovery path.
- Empty templates for a recovery guide, asset inventory, and recovery drill.
- Hard safety boundaries: no secrets in Git, no blind automation, and no untested recovery claims.

## Use with Codex

1. Install this folder as a local Codex skill. On macOS, many setups use `~/.codex/skills/ourvestiges`; on Windows, many use `%USERPROFILE%\.codex\skills\ourvestiges`. If your Codex location differs, use that configured skill location instead.
2. Restart or refresh Codex if needed.
3. Ask: `Use $ourvestiges to help me make my work safe to take over.`

If you are not comfortable with setup, open this page in Codex and ask it to guide you through the installation one step at a time. Do not paste passwords, recovery codes, API tokens, or private keys into the chat.

## Chinese quick start / 中文快速开始

1. 把本仓库作为本地 Codex skill 安装到你的 Codex skills 目录。
2. 打开 Codex 后直接说：`使用 $ourvestiges，帮我把工作做成可以安全接手的方案。`
3. 默认选择“简易模式”。它会一次只问一个问题，并给出推荐选项、详细说明和稍后补做的选项。

不要把密码、恢复码、API token、私钥或真实备份数据提交到这个公开仓库，也不要贴到聊天里。

## Repository contents

- [SKILL.md](SKILL.md): the operational guidance for Codex.
- [PRINCIPLES.md](PRINCIPLES.md): the stable recovery-first principles.
- [references](references): detailed operating model and Codex-first guidance.
- [assets](assets): empty templates that the skill can copy into a user's private handover kit.

## License

MIT. See [LICENSE](LICENSE).
