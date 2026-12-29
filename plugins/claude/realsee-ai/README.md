# Realsee AI

Manage VR spaces and projects in Claude with your Realsee team. Find a tour, review its traffic, organize albums, or prepare a floor plan or model. The plugin includes 16 skills and one remote Realsee connection. You can use it without installing the Realsee CLI.

## Connect Console and Editor

Console and Editor share one connection to `https://mcp.realsee.ai/mcp`. Sign in once per host and use the same authorized team for both.

Check the existing connection first. If the endpoint changed, sign in again. Previous grants cannot be transferred.

### Browser sign-in

Sign-in is unsupported if the host cannot open a browser. Stop and restart from a local client of the same host that can open the system browser. Realsee CLI login cannot authorize the plugin.

1. In local Claude Code, open `/mcp`. Your administrator may need to enable access. Select the existing service and start its native sign-in.
2. Confirm the account and team in the browser. If the host returns automatically, no code is needed. If the official flow displays a one-time code, enter it yourself only in the original prompt for the same client, session and service.
3. Reopen `/mcp` in the original Claude client and check that service’s status.

Never send credentials in chat. The agent must never request or relay sign-in links, codes, callbacks or tokens.

A different client may have a separate session. If the original host still shows the service as disconnected, stop there. Continue only in a client where you verified the connection.

### Verify the team

If you use both regions, specify the region first. Each connection authorizes one team. If access is denied, check the same team in Console. Signing in again won’t grant permissions. To switch teams or renew an expired connection, reauthorize through your host’s MCP settings. Verify the team again before continuing. Approve each write only once for the exact team, target and change.

Claude Code gets its write approval hooks from the Realsee marketplace entry. The standalone ZIP does not include those hooks. If the client cannot ask you to approve each change, use it only for read-only tasks.

## Try a workflow

- Find recently updated spaces and group them by owner.
- Compare last week's visits for two spaces.
- Show the available downloads for a space and quote a new floor plan.

Review the target, impact, and cost before approving a change. Some operations use hosting or export credits. Keep private download links and credentials out of shared conversations.

## Updates and access

In Claude Code, open `/plugin`, select Marketplaces, choose **realsee**, and enable automatic updates. Start a new session or run `/reload-plugins` to load updates. To disconnect, use your host's MCP or connector settings.

[Realsee Developer](https://developer.realsee.ai/plugins) · [Support](https://github.com/realsee-developer/realsee-ai/issues) · [Privacy](https://www.realsee.ai/policies/privacy-policy) · [Terms](https://www.realsee.ai/policies/terms-of-service)
