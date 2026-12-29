<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/realsee-logo-dark.png">
  <img src="assets/realsee-logo.png" width="64" height="64" alt="Realsee">
</picture>

# Realsee AI for Antigravity

Find your VR spaces, check visits, and review available deliverables. Realsee AI uses the permissions you already have in the team you select. The plugin includes 16 skills and connects directly to Realsee over HTTPS. The separate Realsee CLI is optional.

## Install

Download the **plugin** ZIP ending in `-antigravity.zip` and check its digest against `SHA256SUMS`. Extract it into a new folder named `realsee-ai` with `plugin.json` at the top level. From the parent directory, run the following commands.

```sh
agy plugin validate --strict ./realsee-ai
agy plugin install ./realsee-ai
agy plugin list --json
```

If you only use the desktop app or IDE, place the folder in `~/.gemini/config/plugins/` for all workspaces or `.agents/plugins/` for a single trusted workspace. Choose one location. Check for a previously imported copy or a manually configured server before installing. The separate skills ZIP contains instructions only.

## Connect Console and Editor

Console and Editor share one connection to `https://mcp.realsee.ai/mcp`. Sign in once per host and use the same authorized team for both.

Check the existing connection first. If the endpoint changed, sign in again. Previous grants cannot be transferred.

### Browser sign-in

Sign-in is unsupported if the host cannot open a browser. Stop and restart from a local client of the same host that can open the system browser. Realsee CLI login cannot authorize the plugin.

Both [official Antigravity OAuth flows](https://antigravity.google/docs/mcp/#oauth) require a one-time code after browser authorization. Live authorization with Realsee has not been verified.

1. Select `realsee-ai_mcp` (plugin service key `mcp`).
   - **Desktop** — Open **Plugins → Installed → MCP Servers** and choose **Authenticate** next to that service.
   - **Antigravity CLI** — Run `/mcp`, select the service marked `[Auth Needed]`, press Enter and choose **Authenticate**.
2. Confirm the account and team in the browser. Enter the one-time code yourself only in the original prompt for the same client, session and service.
   - **Desktop** — Use **Enter authorization code** for that service and choose **Submit**.
   - **Antigravity CLI** — Enter the code in the terminal session that opened the browser.
3. Check the service under **MCP Servers** on desktop or run `/mcp` again in the original terminal.

Never send credentials in chat. The agent must never request or relay sign-in links, codes, callbacks or tokens.

A different client may have a separate session. If the original host still shows the service as disconnected, stop there. Continue only in a client where you verified the connection.

### Verify the team

If you use both regions, specify the region first. Each connection authorizes one team. If access is denied, check the same team in Console. Signing in again won’t grant permissions. To switch teams or renew an expired connection, reauthorize through your host’s MCP settings. Verify the team again before continuing. Approve each write only once for the exact team, target and change.

If your role changes, restart the connection and check the team again. Sign out through the host to disconnect. Remote Agents sign-in remains unverified.

Review the target, impact and price before confirming any risky or billable action. Approve the specific tool call in Antigravity. Avoid granting permanent approval for all tools.

## Install an update or restore an earlier version

Local installs need a manual update. Keep the previous verified archive. Extract the new release into a clean folder and repeat the validation and installation steps. Antigravity CLI 1.6.1 replaces an existing installation with the same name. Check the version, enabled state, and connected team after updating. To roll back, repeat these steps with the earlier archive. For a manually placed folder, replace the entire folder instead of merging files.

If sign-in fails, check whether your Realsee service supports Antigravity registration. Report the host version and the step that failed. Never share codes, tokens, callback links or private project data.

[Support](https://github.com/realsee-developer/realsee-ai/issues) · [Privacy](https://www.realsee.ai/policies/privacy-policy) · [Terms](https://www.realsee.ai/policies/terms-of-service)
