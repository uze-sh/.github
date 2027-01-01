<div align="center">

# uze

**The toolchain for coding agents.**

Packages, a terminal workspace and extensions, across the agents you use.

<p>
  <img src="https://raw.githubusercontent.com/uze-sh/.github/main/profile/uze-demo.gif" alt="The uze workspace: several coding agents at once, each on its own branch in its own worktree" width="860" />
</p>

[Website](https://uze.sh) · [Docs](https://uze.sh/docs) · [X](https://x.com/uze_sh) · [Reddit](https://reddit.com/r/uze_sh)

</div>

- **[Packages](https://uze.sh/docs/plugins).** Install a plugin once, and
  Claude Code, Codex, OpenCode and Antigravity each receive it in their own
  format, beside one `AGENTS.md` they all read.
- **[Workspace](https://uze.sh/docs/workspace).** Run your agents side by side
  in one terminal, each in a git worktree of its own if you want.
- **[Extensions](https://uze.sh/docs/workspace/extensions).** Put what you need
  beside your agents: specs, diagrams, code, reviews, or one you write.

It is not an agent itself: no model, no API key, and your agents keep their own
logins.

### Install

macOS and Linux:

```sh
curl -fsSL https://uze.sh/i | sh
```

Windows:

```powershell
irm https://uze.sh/i | iex
```
