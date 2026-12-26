# Docker and MCP quickstart

From a trusted machine with Docker Compose v2, clone this repository and run:

```bash
git clone https://github.com/flintbayhq/flintbay.git
cd flintbay
docker compose up -d
```

No environment file is needed for local use. Open http://localhost:19580, sign in as
`admin` / `admin`, and change the password before exposing the deployment. For remote
access use HTTPS and set `FLINTBAY_PUBLIC_URL` to the external origin. MCP is enabled by
default at `/mcp`; see [environment](../environment.md) and [reverse proxy](../reverse-proxy.md).

The `latest` tag moves. At the time of this guide's check it resolved to 0.1.12;
the newer widget catalogue, templates, page preview and 53-tool MCP surface require
a later release containing those features. Check the image's release notes and the
client's tool list; do not assume an older image provides the examples below. For
production, [pin a release and back up before upgrading](../upgrading.md).

Use **Create** and **Submit** to create a workspace, then a screen and a page. Open the
menu and choose **Administration → API Keys → Create Key**. Choose a
name, expiry and the least-privileged preset (read-only for inspection, dashboard for
building pages). From this release, the dashboard preset includes
`widget_catalogue:manage`. Keys created before the upgrade keep their stored scopes;
rotation preserves those scopes too. Create a new key to acquire the permission.
Copy the key once. Its owner's workspace role also limits access. Leave
`allow_destructive` off unless needed. See [API keys](../api-keys.md).
On releases that support workspace-scoped keys, select a workspace to restrict the
key further. Workspace administrators must explicitly enable sharing observations
with external models before an agent can see those values; see [data boundaries](../upgrading.md#mcp-data-boundaries).

Replace `<YOUR_MCP_KEY>` locally, not in a committed file. Use the actual HTTPS URL
for a remote deployment. Treat client config and command history as sensitive.

## Connect a client

**Claude Code** (shell command; beware shell history):

```bash
claude mcp add --transport http flintbay http://localhost:19580/mcp \
  --header 'Authorization: Bearer <YOUR_MCP_KEY>'
```

**Cursor** (`.cursor/mcp.json`):

```json
{"mcpServers":{"flintbay":{"url":"http://localhost:19580/mcp","headers":{"Authorization":"Bearer <YOUR_MCP_KEY>"}}}}
```

**VS Code** (`.vscode/mcp.json`):

```json
{"servers":{"flintbay":{"type":"http","url":"http://localhost:19580/mcp","headers":{"Authorization":"Bearer <YOUR_MCP_KEY>"}}}}
```

**OpenCode v2** (`opencode.json`):

```json
{"mcp":{"servers":{"flintbay":{"type":"remote","url":"http://localhost:19580/mcp","headers":{"Authorization":"Bearer <YOUR_MCP_KEY>"}}}}}
```

**Claude Desktop** (local `claude_desktop_config.json`, using Node and the
third-party `mcp-remote` bridge):

```json
{"mcpServers":{"flintbay":{"command":"npx","args":["mcp-remote@0.19.1","http://localhost:19580/mcp","--header","Authorization:Bearer <YOUR_MCP_KEY>"]}}}
```

Restart or reconnect the client. These are client configurations, not a Flintbay npx
package. The bridge is third-party code; review it before use. Version 0.19.1 is
an example pin, not an endorsement or an automatic update. Its header argument can
expose the key to local process inspection; protect the client configuration and host.

## Check and revoke

Ask the agent to call `list_workspaces()`: expect a JSON array of accessible workspaces
(an empty array means none yet). Call `set_active_workspace(workspace_id)` with an ID,
then `list_screens()`; a JSON array, even empty, proves `screen:view`. A 403 means the
key scope or owner's role does not allow that operation; a 401 means authentication failed.
Tool availability alone does not prove access. Avoid testing permission by sending a
device command.

To revoke: sign in as deployment administrator, open **Administration → API Keys**,
revoke the selected key. Remove it from the client's configuration. A later
API-backed tool call such as `list_screens()` fails with API HTTP 401 immediately; an
already executing request is not cancelled. MCP HTTP transport can cache a successful
authentication for up to 60 seconds: tool listing, local workspace selection or public
metadata can still work within that window, but protected API calls fail. Once the cache
expires the transport itself rejects the key. Reconnect with a new key if needed.

For agent examples see [SKILL.md](SKILL.md).
For the separate Docker-launcher question see the [npx evaluation](npx-evaluation.md).
