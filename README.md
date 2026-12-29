# Realsee AI Public Beta · 0.3.2

The Realsee AI plugin includes 16 skills for Codex, Claude Code, and Antigravity. Sign in once per app to use Console and Editor on realsee.ai.

Console and Editor share one connection to `https://mcp.realsee.ai/mcp`. Sign in once per host and use the same authorized team for both.

## Install the plugin

Paste this into Codex, Claude Code, or Antigravity.

> Use https://developer.realsee.ai/plugins.md to install Realsee AI in this app, help me sign in, and verify my team without changing any project data.

Choose your team in the browser. Your assistant can verify the connection after you approve it. If your app can’t install plugins, [connect over MCP](https://developer.realsee.ai/mcp) instead.

## Browser sign-in

Check the existing connection first. Authorize `realsee-ai` once in the host. Sign-in is unsupported if the host cannot open a browser. Stop and restart from a local client of the same host that can open the system browser. The optional Realsee CLI has its own login and cannot authorize the plugin.

For a direct connection, add `https://mcp.realsee.ai/mcp` in your app’s remote MCP settings. Skip this step if the plugin is already connected. Check the account, team, and permissions in the browser. If you see a return address, verify its domain and path before continuing. If you don’t recognize it, cancel and stay on Realsee. Never share an authorization code in chat.

| Local client | Start sign-in | Check the original host |
| --- | --- | --- |
| Codex desktop | Open Realsee AI’s MCP connection and choose **Connect**. | Reopen the service and check its status. |
| Claude Code | In `/mcp`, select the service and start sign-in. | Return to `/mcp` and check the entry. |
| Antigravity desktop | Open **Plugins → Installed → MCP Servers** and choose **Authenticate** beside `realsee-ai_mcp`. | Enter the browser’s one-time code in **Enter authorization code**, select **Submit** and check that service. |
| Antigravity CLI | Run `/mcp`, select the service marked `[Auth Needed]`, press Enter and choose **Authenticate**. | Enter the browser’s one-time code in the original terminal prompt and check `/mcp`. |

Both [Antigravity flows](https://antigravity.google/docs/mcp/#oauth) require code entry. Live authorization with Realsee has not been verified.

Confirm the account and team in the browser. If the host returns automatically, no code is needed. If the official flow displays a one-time code, enter it yourself only in the original prompt for the same client, session and service. Never send credentials in chat. The agent must never request or relay sign-in links, codes, callbacks or tokens.

Return to the original host and check the service. If the original host still shows the service as disconnected, stop there. Continue only in a client where you verified the connection. Each connection authorizes one team. If access is denied, check the same team in Console. Signing in again won’t grant permissions. To switch teams or renew an expired connection, reauthorize through your host’s MCP settings. Verify the team again before continuing. Each write requires one-time approval.

## Install and update

Use one plugin per host. The plugin includes the skills. Remove any duplicate standalone skills first. For a previous test installation, check its source and remove it before switching channels.

### Codex

Add the marketplace from `realsee-developer/realsee-ai` with Git reference `v0.3.2`. Leave the sparse path blank. Install **Realsee AI** and choose **Connect**. To upgrade, select the new release tag, refresh the marketplace and update the plugin. Check the installed version before using it.

### Claude Code

```sh
claude plugin marketplace add 'realsee-developer/realsee-ai#v0.3.2'
claude plugin install realsee-ai@realsee
claude plugin list --json
```

For a new tag, change the marketplace source to that tag, run `claude plugin marketplace update realsee` and `claude plugin update realsee-ai@realsee`, then run `/reload-plugins`. The marketplace supplies the write approval hooks.

### Antigravity

Download [the plugin ZIP](https://github.com/realsee-developer/realsee-ai/releases/download/v0.3.2/realsee-ai-plugin-0.3.2-antigravity.zip), verify it against SHA256SUMS and extract into a clean `realsee-ai` directory. Run these commands from its parent folder.

```sh
agy plugin validate --strict ./realsee-ai
agy plugin install ./realsee-ai
agy plugin list --json
```

Repeat with the new archive to upgrade. Keep the previous archive for rollback. After any update, verify the connected team. Confirm the target, impact and cost before risky or billable actions. Use read-only tasks if your host cannot prompt before each write.

## Install or update the optional CLI

Pair the CLI with [Skills](https://developer.realsee.ai/skills) for repeatable terminal workflows. Use Node.js 22.18 or later. The npm package includes executables for macOS, Windows, and Linux (glibc) on x64 and arm64.

```sh
npm install -g @realsee/realsee-ai-cli@beta
realsee-ai --version
realsee-ai doctor
```

Repeat the npm command to update. To install this exact release, use `@realsee/realsee-ai-cli@0.3.2`.

## Guides and support

[Plugin](https://developer.realsee.ai/plugins) · [MCP](https://developer.realsee.ai/mcp) · [CLI](https://developer.realsee.ai/cli) · [Skills](https://developer.realsee.ai/skills) · [Tutorials](https://developer.realsee.ai/docs/agents)

Ask in [Discord #developer-help](https://discord.gg/JvxBZJkbNZ). Report [plugin issues](https://github.com/realsee-developer/realsee-ai/issues) or [skill issues](https://github.com/realsee-developer/skills/issues) with your host version and steps to reproduce. Remove private data. See [SECURITY.md](SECURITY.md) for private reports.
